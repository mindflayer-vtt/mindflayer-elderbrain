<script setup lang="ts">
definePageMeta({ alias: ['/elderbrain/system'] });
const { session } = useAdmin();
const keyboardLayouts = ref<{ value: string; label: string }[]>([]);
const keyboardSelected = ref("");
const keyboardBusy = ref(false);
const keyboardMessage = ref("");
const caCertificate = ref<File>();
const caPrivateKey = ref<File>();
const caTrustRoot = ref<File>();
const caInputVersion = ref(0);
const confirmCA = ref(false);
const caBusy = ref(false);
const caMessage = ref("");
function chooseCA(event: Event, field: 'certificate' | 'key' | 'root') {
  const file = (event.target as HTMLInputElement).files?.[0];
  if (field === 'certificate') caCertificate.value = file;
  if (field === 'key') caPrivateKey.value = file;
  if (field === 'root') caTrustRoot.value = file;
}
async function saveCA() {
  if (!caCertificate.value || !caPrivateKey.value || !caTrustRoot.value || !confirmCA.value) return;
  caBusy.value = true;
  caMessage.value = "";
  try {
    await $fetch("/elderbrain/api/system/tls-authority", { method: "POST", retry: 0, timeout: 125000,
      headers: { "x-elderbrain-request": "1", "x-csrf-token": session.value.csrf },
      body: { certificate: await caCertificate.value.text(), privateKey: await caPrivateKey.value.text(),
        trustRoot: await caTrustRoot.value.text() } });
    caMessage.value = "Certificate authority installed. Trust the new root on remote devices before reconnecting.";
    caPrivateKey.value = undefined;
    caCertificate.value = undefined;
    caTrustRoot.value = undefined;
    caInputVersion.value += 1;
    confirmCA.value = false;
  } catch { caMessage.value = "Certificate authority installation failed. Check that the CA key matches, the root signs the CA, and the uploaded certificates permit signing."; }
  finally { caBusy.value = false; }
}
async function loadKeyboard() {
  try {
    const value = await $fetch<{ layouts: { value: string; label: string }[]; configured: string }>("/elderbrain/api/system/keyboard");
    keyboardLayouts.value = value.layouts;
    keyboardSelected.value = value.configured;
  } catch { keyboardMessage.value = "Keyboard settings are unavailable."; }
}
async function saveKeyboard() {
  keyboardBusy.value = true;
  keyboardMessage.value = "";
  try {
    await $fetch("/elderbrain/api/system/keyboard", { method: "PUT", body: { layout: keyboardSelected.value },
      headers: { "x-elderbrain-request": "1", "x-csrf-token": session.value.csrf } });
    keyboardMessage.value = "Keyboard layout saved for future boots and applied to the current display when available.";
  } catch { keyboardMessage.value = "Could not save the keyboard layout."; }
  finally { keyboardBusy.value = false; }
}
const checking = ref(false);
const error = ref('');
const statusError = ref('');
const confirmUpdate = ref(false);
const confirmDowntime = ref(false);
const submitting = ref(false);
const jobsAvailable = ref(false);
const powerPending = ref(false);
const updateNotice = ref('');
const powerNotice = ref('');
const powerAction = ref<'' | 'reboot' | 'shutdown'>('');
const confirmPower = ref(false);
const jobs = ref<{ id: string; kind: string; state: string; stage?: string; error?: string;
  request?: { version?: string; manifestSha256?: string };
  result?: { remoteBackup?: { state: string; failurePolicy?: string }; backup?: { state: string; checkpoint?: string } } }[]>([]);
const active = computed(() => powerPending.value || jobs.value.some(job => ['queued', 'running'].includes(job.state)));
const latestUpdate = computed(() => jobs.value.find(job => job.kind === 'update' &&
  job.request?.version === result.value?.release?.version &&
  job.request?.manifestSha256 === result.value?.release?.manifestSha256));
let timer: ReturnType<typeof setInterval> | undefined;
let refreshing = false;
let disposed = false;
const result = ref<{ installedHostVersion: string; installedReleaseSequence: number; state: string; release: null | {
  version: string; releaseSequence: number; recoveryApi: number; hostVersion: string; setupVersion: string; notes: string; downtimeSeconds: number; compatible: boolean; manifestSha256: string;
} }>();
async function refreshReleaseStatus() {
  try {
    const value = await $fetch<typeof result.value>('/elderbrain/api/system/release', { retry: 0, timeout: 10000 });
    if (!disposed) result.value = value;
  } catch { if (!disposed) statusError.value = 'Installed release status is unavailable.'; }
}
async function refreshJobs() {
  if (refreshing) return;
  refreshing = true;
  try {
    const [next, power] = await Promise.all([
      $fetch<typeof jobs.value>('/elderbrain/api/jobs', { retry: 0, timeout: 10000 }),
      $fetch<{ pending: boolean }>('/elderbrain/api/system/power', { retry: 0, timeout: 10000 }),
    ]);
    if (!disposed) { jobs.value = next; powerPending.value = power.pending === true; jobsAvailable.value = true; }
  } catch { if (!disposed) jobsAvailable.value = false; }
  finally { refreshing = false; }
}
function choosePower(action: 'reboot' | 'shutdown') {
  if (!jobsAvailable.value || active.value || submitting.value) return;
  powerAction.value = action;
  confirmPower.value = false;
}
function cancelPower() {
  powerAction.value = '';
  confirmPower.value = false;
}
async function requestPower() {
  if (!powerAction.value || !confirmPower.value || !jobsAvailable.value || active.value || submitting.value) return;
  const action = powerAction.value;
  submitting.value = true;
  try {
    const job = await $fetch<(typeof jobs.value)[number]>('/elderbrain/api/system/power', {
      method: 'POST', retry: 0, timeout: 15000,
      headers: { 'x-elderbrain-request': '1', 'x-csrf-token': session.value.csrf },
      body: { action, confirmPower: true },
    });
    jobs.value = [job, ...jobs.value.filter(value => value.id !== job.id)];
    powerNotice.value = `${action === 'reboot' ? 'Reboot' : 'Shutdown'} accepted. The protected host job will continue if this page disconnects.`;
    cancelPower();
  } catch {
    jobsAvailable.value = false;
    powerNotice.value = 'Power request status is uncertain or was rejected. Wait for host status to reconnect before trying again.';
  } finally { submitting.value = false; }
}
async function update() {
  const release = result.value?.release;
  if (!release?.compatible || !confirmUpdate.value || !confirmDowntime.value || !jobsAvailable.value || active.value || submitting.value) return;
  submitting.value = true;
  try {
    const job = await $fetch<(typeof jobs.value)[number]>('/elderbrain/api/system/update', {
      method: 'POST', retry: 0, timeout: 15000,
      headers: { 'x-elderbrain-request': '1', 'x-csrf-token': session.value.csrf },
      body: { version: release.version, manifestSha256: release.manifestSha256, confirmUpdate: true, confirmDowntime: true },
    });
    jobs.value = [job, ...jobs.value.filter(value => value.id !== job.id)];
    updateNotice.value = 'Update submitted. The host job continues if this page closes. Setup will reconnect after service downtime.';
  } catch {
    jobsAvailable.value = false;
    updateNotice.value = 'Request status uncertain or rejected. Wait for the job list to reconnect and inspect it before retrying.';
  } finally { submitting.value = false; confirmUpdate.value = false; confirmDowntime.value = false; }
}
onMounted(() => { void refreshReleaseStatus(); void refreshJobs(); void loadKeyboard(); timer = setInterval(() => void refreshJobs(), 5000); });
onBeforeUnmount(() => { disposed = true; clearInterval(timer); });
async function check() {
  if (checking.value) return;
  checking.value = true;
  error.value = '';
  updateNotice.value = '';
  confirmUpdate.value = false;
  confirmDowntime.value = false;
  try {
    result.value = await $fetch<typeof result.value>('/elderbrain/api/system/check', { method: 'POST', body: {}, retry: 0, timeout: 40000,
      headers: { 'x-elderbrain-request': '1', 'x-csrf-token': session.value.csrf } });
  } catch { error.value = 'Release check failed. Check the configured release source and network connection, then retry.'; }
  finally { checking.value = false; }
}
</script>
<template>
  <div class="space-y-6">
    <h1 class="text-3xl font-bold">System</h1>
    <UCard>
      <template #header><h2 class="text-xl font-semibold">Appliance keyboard</h2></template>
      <div class="space-y-3">
        <p>Choose the physical keyboard layout used on the appliance. This setting survives display restarts and reboots.</p>
        <USelectMenu v-model="keyboardSelected" aria-label="Permanent keyboard layout" :items="keyboardLayouts" value-key="value" :search-input="{ placeholder: 'Search keyboard layouts…' }" class="w-full" />
        <UButton :disabled="!keyboardSelected || keyboardBusy" :loading="keyboardBusy" @click="saveKeyboard">Save keyboard layout</UButton>
        <UAlert v-if="keyboardMessage" :title="keyboardMessage" />
      </div>
    </UCard>
    <UCard>
      <template #header><h2 class="text-xl font-semibold">HTTPS certificate authority</h2></template>
      <div class="space-y-3">
        <p>Replace the appliance-generated signing CA with your PEM CA certificate, matching private key and trusted root certificate. Elderbrain will issue new certificates for its current hostnames and IP addresses. The private key stays in root-only host storage and is included in configuration backups; protect those backups accordingly.</p>
        <p class="text-sm text-warning">This rotates browser trust. Remote browsers may disconnect until they trust the uploaded root. Export a backup first.</p>
        <label class="block">CA certificate (PEM) <input :key="`cert-${caInputVersion}`" class="block" type="file" accept=".pem,.crt" @change="chooseCA($event, 'certificate')" /></label>
        <label class="block">CA private key (PEM) <input :key="`key-${caInputVersion}`" class="block" type="file" accept=".pem,.key" @change="chooseCA($event, 'key')" /></label>
        <label class="block">Trust root certificate (PEM) <input :key="`root-${caInputVersion}`" class="block" type="file" accept=".pem,.crt" @change="chooseCA($event, 'root')" /></label>
        <UCheckbox v-model="confirmCA" label="I understand this changes HTTPS trust and may disconnect remote browsers." />
        <UButton :disabled="!caCertificate || !caPrivateKey || !caTrustRoot || !confirmCA || caBusy" :loading="caBusy" @click="saveCA">Install certificate authority</UButton>
        <UAlert v-if="caMessage" :title="caMessage" />
      </div>
    </UCard>
    <UCard>
      <template #header><h2 class="text-xl font-semibold">Elderbrain updates</h2></template>
      <div class="space-y-4">
        <p>Check the configured release source for signed host and Setup versions. Checking does not install software or interrupt Foundry.</p>
        <UAlert v-if="statusError" color="warning" :title="statusError" />
        <p v-if="result">Installed host: {{ result.installedHostVersion }} — accepted release sequence {{ result.installedReleaseSequence }}</p>
        <UButton :loading="checking" :disabled="checking" @click="check">Check for updates</UButton>
        <UAlert v-if="error" color="error" :title="error" />
        <template v-if="result">
          <UAlert v-if="result.state === 'not-configured'" color="warning" title="Release source not configured" description="Configure the appliance release source and trusted public signing key before checking for updates." />
          <template v-if="result.release">
            <h3 class="text-lg font-semibold">Release {{ result.release.version }}</h3>
            <dl class="grid grid-cols-2 gap-2">
              <dt>Host version</dt><dd>{{ result.release.hostVersion }}</dd>
              <dt>Setup version</dt><dd>{{ result.release.setupVersion }}</dd>
              <dt>Release sequence</dt><dd>{{ result.release.releaseSequence }}</dd>
              <dt>Recovery API</dt><dd>{{ result.release.recoveryApi }}</dd>
              <dt>Expected service downtime</dt><dd>{{ result.release.downtimeSeconds }} seconds</dd>
            </dl>
            <p class="whitespace-pre-wrap break-words">{{ result.release.notes }}</p>
            <UAlert v-if="!result.release.compatible" color="warning" title="This release is incompatible with the installed platform or configuration schema." />
            <template v-else>
              <UAlert color="info" title="Release signature verified" description="Update now downloads and verifies missing artifacts, prepares the runtime and creates a recovery checkpoint before activation. Preparation may take longer than the service downtime estimate." />
              <UCheckbox v-model="confirmUpdate" label="Download and install this signed Elderbrain release." />
              <UCheckbox v-model="confirmDowntime" label="Allow Foundry, Setup and display browsers to stop temporarily." />
              <UButton :loading="submitting" :disabled="submitting || !confirmUpdate || !confirmDowntime || !jobsAvailable || active" @click="update">Update now</UButton>
              <UAlert v-if="latestUpdate?.state === 'failed'" color="error" title="Update failed" :description="latestUpdate.error || 'Inspect the update job below for details before retrying.'" />
              <UAlert v-else-if="updateNotice" color="info" :title="updateNotice" />
            </template>
          </template>
        </template>
      </div>
    </UCard>
    <UCard>
      <template #header><h2 class="text-xl font-semibold">Power</h2></template>
      <div class="space-y-4">
        <p>Reboot or shut down the appliance through the protected host job queue. Active updates, restores and configuration transactions block power requests.</p>
        <UAlert color="info" title="Pre-shutdown protection" description="Every accepted power request first creates a read-only local checkpoint. If enabled on the Backups page, the appliance also attempts a bounded remote backup; an offline destination leaves the exact local archive and checkpoint pinned for retry after boot." />
        <div class="flex flex-wrap gap-3">
          <UButton color="warning" variant="outline" :disabled="submitting || !jobsAvailable || active" @click="choosePower('reboot')">Reboot appliance</UButton>
          <UButton color="error" variant="outline" :disabled="submitting || !jobsAvailable || active" @click="choosePower('shutdown')">Shut down appliance</UButton>
        </div>
        <div v-if="powerAction" class="space-y-3 rounded-lg border border-default p-4">
          <p class="font-semibold">Confirm {{ powerAction }}</p>
          <p>Foundry, Setup and all display browsers will stop. {{ powerAction === 'shutdown' ? 'Someone must physically power the appliance on again.' : 'The page should reconnect after boot.' }}</p>
          <UCheckbox v-model="confirmPower" :label="`I understand and want to ${powerAction} the appliance now.`" />
          <div class="flex flex-wrap gap-3">
            <UButton :color="powerAction === 'shutdown' ? 'error' : 'warning'" :loading="submitting" :disabled="submitting || !confirmPower || !jobsAvailable || active" @click="requestPower">Confirm {{ powerAction }}</UButton>
            <UButton variant="ghost" :disabled="submitting" @click="cancelPower">Cancel</UButton>
          </div>
        </div>
        <UAlert v-if="powerNotice" color="info" :title="powerNotice" />
      </div>
    </UCard>
    <UAlert v-if="!jobsAvailable" color="warning" title="Host job status unavailable" description="Waiting to reconnect. Update and power submission stay disabled until host status is known." />
    <UAlert v-else-if="active" color="info" title="A host operation is active. Wait for it to finish before starting another operation." />
    <UCard>
      <template #header><h2 class="text-xl font-semibold">Update jobs</h2></template>
      <p v-if="!jobs.some(job => job.kind === 'update')">No update jobs recorded.</p>
      <ul v-else class="space-y-3">
        <li v-for="job in jobs.filter(job => job.kind === 'update')" :key="job.id">
          <p>Update: {{ job.state }}<span v-if="job.stage"> — {{ job.stage }}</span></p>
          <p class="text-sm break-all">Job {{ job.id }}</p>
          <p v-if="job.result?.remoteBackup" class="text-sm">Pre-update remote backup: {{ job.result.remoteBackup.state }}<span v-if="job.result.remoteBackup.failurePolicy"> (failure policy: {{ job.result.remoteBackup.failurePolicy }})</span></p>
          <p v-if="job.error">{{ job.error }}</p>
        </li>
      </ul>
    </UCard>
    <UCard>
      <template #header><h2 class="text-xl font-semibold">Power jobs</h2></template>
      <UAlert v-if="powerPending" color="warning" title="A reboot or shutdown is pending on this boot." />
      <p v-if="!jobs.some(job => job.kind === 'power')">No power jobs recorded.</p>
      <ul v-else class="space-y-3">
        <li v-for="job in jobs.filter(job => job.kind === 'power')" :key="job.id">
          <p>Power request: {{ job.state }}<span v-if="job.stage"> — {{ job.stage }}</span></p>
          <p class="text-sm break-all">Job {{ job.id }}</p>
          <p v-if="job.result?.backup" class="text-sm">Data protection: {{ job.result.backup.state }}<span v-if="job.result.backup.checkpoint"> · checkpoint {{ job.result.backup.checkpoint }}</span></p>
          <p v-if="job.error">{{ job.error }}</p>
        </li>
      </ul>
    </UCard>
  </div>
</template>

<script lang="ts">
    import { DBState } from 'src/ts/stores.svelte';
    import Hub from "./Realm/RealmMain.svelte";
    import { OpenRealmStore, RealmInitialOpenChar, openCharacterManager } from "src/ts/stores.svelte";
    import { dbTransferSizeStore, transferSizeWarningDismissed } from "src/ts/transferSize";
    import { ArrowLeft, ChevronDown, TriangleAlertIcon, XIcon } from "@lucide/svelte";
    import { getVersionString } from "src/ts/globalApi.svelte";
    import { language } from "src/lang";
    import { getRisuHub, type hubType } from "src/ts/characterCards";
    import RisuHubIcon from "./Realm/RealmHubIcon.svelte";
    import RisuHubIconSkeleton from "./Realm/RealmHubIconSkeleton.svelte";
    import RealmTosGate from "./Realm/RealmTosGate.svelte";
    import { risuTosAccepted } from "src/ts/alert";
    import Title from "./Title.svelte";
    import { updateInfoStore, updatePopupStore } from "src/ts/update";
    import { isSecureContext } from "src/ts/secureContext";
    import { openSettings, SettingsRoute } from "src/ts/routing";
    import ShButton from "./GUI/ShButton.svelte";

    let realmOpen = $state(!DBState.db.hideRealm);

    // The home screen is often only passed through: on a phone the user opens
    // the app and goes straight into a chat. Ask the hub for its cards only
    // once home has stayed up for a moment, so its full-size card images (up
    // to a few MB) do not compete with the chat body on a slow remote link.
    const HUB_LOAD_DELAY_MS = 1500;
    let hubReady = $state(false);
    $effect(() => {
      const timer = setTimeout(() => { hubReady = true; }, HUB_LOAD_DELAY_MS);
      return () => clearTimeout(timer);
    });

    // The home screen only previews the hub: a fixed number of cards, so the space can be
    // reserved before the list arrives. "Get More" opens the full list.
    const realmPreviewCount = 6

    // The preview and the full list behind "Get More" start from the same request, so it is
    // made once and shared. It is asked again when it gets old or the blocked creators change,
    // and a failed load is never kept.
    const realmListMaxAge = 5 * 60 * 1000
    let realmList: { key: string, time: number, promise: Promise<hubType[]> } | null = null

    function loadRealmList(){
        const key = JSON.stringify(DBState.db.blockedRealmCreators ?? [])
        if(!realmList || realmList.key !== key || Date.now() - realmList.time > realmListMaxAge){
            const entry = {
                key,
                time: Date.now(),
                promise: getRisuHub({
                    search: '',
                    page: 0,
                    nsfw: false,
                    sort: 'recommended'
                })
            }
            entry.promise.then((charas) => {
                if(charas.length === 0 && realmList === entry){
                    realmList = null
                }
            })
            realmList = entry
        }
        return realmList.promise
    }

    const fmtMB = (n: number) => `${Math.round(n / 1024 / 1024)} MB`;
</script>
<div class="h-full w-full flex flex-col overflow-y-auto items-center">
    {#if !$OpenRealmStore}
      <Title />
      <h3 class="text-textcolor2 mt-1">v{getVersionString()}</h3>
      {#if $updateInfoStore?.hasUpdate}
        <button
          class="mt-1.5 px-3 py-1 rounded-full text-sm font-medium transition-colors
            {$updateInfoStore.severity === 'optional'
              ? 'bg-green-900/30 text-green-400 border border-green-800/50 hover:bg-green-900/50'
              : 'bg-red-900/30 text-red-400 border border-red-800/50 hover:bg-red-900/50'}"
          onclick={() => updatePopupStore.set($updateInfoStore)}
        >
          {#if $updateInfoStore.severity === 'outdated'}
            ⚠ {language.updateOutdated.replace('{{version}}', $updateInfoStore.latestVersion)}
          {:else if $updateInfoStore.severity === 'required'}
            ⚠ {language.updateRequired.replace('{{version}}', $updateInfoStore.latestVersion)}
          {:else}
            {language.updateAvailable.replace('{{version}}', $updateInfoStore.latestVersion)}
          {/if}
        </button>
      {/if}
    {/if}
    <div class="w-full flex p-4 flex-col text-textcolor max-w-4xl">
      {#if !$OpenRealmStore}
      {#if !isSecureContext}
        <div class="mt-4 w-full bg-yellow-900/30 border border-yellow-700/40 rounded-md px-4 py-3 flex items-center justify-between gap-3 flex-wrap text-yellow-300">
          <div class="flex items-start gap-2.5 min-w-0 flex-1">
            <TriangleAlertIcon class="size-4 shrink-0 mt-0.5 text-yellow-400" />
            <div class="flex flex-col min-w-0">
              <span class="font-medium text-sm">{language.httpInsecureWarningTitle}</span>
              <span class="leading-relaxed text-sm opacity-90">{language.httpInsecureWarningBody}</span>
            </div>
          </div>
          <ShButton variant="outline" size="sm" onclick={() => openSettings(SettingsRoute.RemoteAccess)}>
            {language.httpInsecureOpenRemoteAccess}
          </ShButton>
        </div>
      {/if}
      {#if $dbTransferSizeStore.overLimit && DBState.db.nodeOnlyTransferSizeWarning !== false && !$transferSizeWarningDismissed}
        <div class="mt-4 w-full bg-yellow-900/30 border border-yellow-700/40 rounded-md px-4 py-3 flex items-center justify-between gap-3 flex-wrap text-yellow-300">
          <div class="flex items-start gap-2.5 min-w-0 flex-1">
            <TriangleAlertIcon class="size-4 shrink-0 mt-0.5 text-yellow-400" />
            <div class="flex flex-col min-w-0">
              <span class="font-medium text-sm">{language.transferSizeWarningTitle}</span>
              <span class="leading-relaxed text-sm opacity-90">{language.transferSizeWarningBody.replace('{{size}}', fmtMB($dbTransferSizeStore.bytes ?? 0))}</span>
            </div>
          </div>
          <div class="flex items-center gap-2 shrink-0">
            <ShButton variant="outline" size="sm" onclick={() => openCharacterManager.set(true)}>
              {language.transferSizeOpenCharacterManager}
            </ShButton>
            <button
              type="button"
              class="text-yellow-400/70 hover:text-yellow-300 cursor-pointer"
              aria-label={language.transferSizeDismiss}
              title={language.transferSizeDismiss}
              onclick={() => transferSizeWarningDismissed.set(true)}
            >
              <XIcon class="size-4" />
            </button>
          </div>
        </div>
      {/if}
      <div class="mt-4 mb-4 w-full border-t border-t-selected"></div>
      <div class="flex items-center gap-2">
        <button
          type="button"
          class="flex-1 flex items-center gap-2 text-2xl font-bold text-left outline-none focus-visible:ring-2 focus-visible:ring-borderc/50 rounded"
          aria-expanded={realmOpen}
          aria-controls="main-realm-section"
          onclick={() => (realmOpen = !realmOpen)}
        >
          <span>Recently Uploaded</span>
          <ChevronDown
            size={20}
            class="shrink-0 transition-transform duration-150 {realmOpen ? 'rotate-180' : ''}"
          />
        </button>
        <button
          type="button"
          class="text-base font-medium p-1 bg-darkbg rounded-md hover:ring-3"
          onclick={() => {
            $OpenRealmStore = true
          }}
        >Get More</button>
      </div>
      <div
        id="main-realm-section"
        role="region"
        aria-hidden={!realmOpen}
        inert={!realmOpen}
      >
        {#if realmOpen && !$risuTosAccepted}
          <RealmTosGate />
        {:else if realmOpen}
          <!-- The skeleton also holds the space during the load delay, so nothing below jumps -->
          {#if !hubReady}
            <div class="w-full flex gap-4 p-2 flex-wrap justify-center">
                <RisuHubIconSkeleton count={realmPreviewCount} />
            </div>
          {:else}
          {#await loadRealmList()}
            <div class="w-full flex gap-4 p-2 flex-wrap justify-center">
                <RisuHubIconSkeleton count={realmPreviewCount} />
            </div>
          {:then charas}
            {#if charas.length > 0}
              <div class="w-full flex gap-4 p-2 flex-wrap justify-center">
                  {#each charas.slice(0, realmPreviewCount) as chara}
                      <RisuHubIcon onClick={() => {
                        $OpenRealmStore = true
                        if(DBState.db.realmDirectOpen){
                            $RealmInitialOpenChar = chara
                        }
                      }} chara={chara} />
                  {/each}
              </div>
            {:else}
              <div class="text-textcolor2">Failed to load {language.hub}...</div>
            {/if}
          {/await}
          {/if}
        {/if}
      </div>
      {:else}
        <div class="flex items-center mt-4">
          <button class="mr-2 text-textcolor2 hover:text-primary" onclick={() => ($OpenRealmStore = false)}>
            <ArrowLeft/>
          </button>
        </div>
        {#if $risuTosAccepted}
          <Hub initialList={loadRealmList()} />
        {:else}
          <RealmTosGate />
        {/if}
      {/if}
  </div>
</div>

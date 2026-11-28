<script lang="ts">
    import { _ } from "svelte-i18n"
    import type { PlayerUIState } from "../game/state/GameUIState.js"
    import Scoreboard from "../shared/Scoreboard.svelte"

    let { players }: { players: readonly PlayerUIState[] | undefined } =
        $props()
</script>

<div class="wait-for-setup">
    <div class="wait-for-setup-message">
        {$_("wait_for_setup.waiting")}
    </div>

    {#if players && players.length > 0}
        <Scoreboard players={players} />
    {/if}
</div>

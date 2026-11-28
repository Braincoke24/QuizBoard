<script lang="ts">
    import { _ } from "svelte-i18n"
    import type { PlayerUIState } from "../game/state/GameUIState.js"
    import type { GameEndAction } from "./GameEndAction.js"
    import { cleanupUnusedMedia } from "../../media/cleanupUnusedMedia.js"
    import { onMount } from "svelte"
    import Scoreboard from "../shared/Scoreboard.svelte"

    let {
        players,
        dispatch,
    }: {
        players: readonly PlayerUIState[] | undefined
        dispatch: (action: GameEndAction) => void
    } = $props()

    function onStartNewGame(): void {
        dispatch({ type: "GAME_ENDED/START_NEW_GAME" })
    }

    onMount(() => {
        cleanupUnusedMedia()
    })
</script>

<div class="game-ended">
    {#if players}
        <Scoreboard players={players} />
    {/if}
    <div class="game-ended-actions">
        <button
            class="start-new-game-button action-button accent"
            onclick={onStartNewGame}
        >
            {$_("game_ended.start_new_game")}
        </button>
    </div>
</div>

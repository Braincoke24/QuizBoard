<script lang="ts">
    import { _ } from "svelte-i18n"
    import type {
        PlayerUIState,
        RankedPlayerUIState,
    } from "../game/state/GameUIState.js"

    let { players }: { players: readonly PlayerUIState[] } = $props()

    let scoreboard = $derived(sortedRankedPlayers(players))

    const FIGURE_SPACE = "\u2007"

    function scoreToAlignedString(score: number, l: number = 5): string {
        const scoreLength = Math.max(
            Math.floor(Math.log10(Math.abs(score))) + 1,
            1,
        )

        let res = FIGURE_SPACE.repeat(l - scoreLength - 1) + score.toString()

        if (score >= 0) {
            res = FIGURE_SPACE + res
        }

        return res
    }

    function sortedRankedPlayers(
        list: readonly PlayerUIState[],
    ): RankedPlayerUIState[] {
        let previousScore: number | undefined
        let previousRank = 0

        return [...list]
            .sort((a, b) => b.score - a.score)
            .map((player, index) => {
                const rank =
                    player.score === previousScore ? previousRank : index + 1

                previousScore = player.score
                previousRank = rank

                return {
                    ...player,
                    rank,
                }
            })
    }
</script>

<div class="scoreboard">
    <div class="scoreboard-label">{$_("scoreboard.results")}</div>

    {#each scoreboard as rankedPlayer}
        <div class="scoreboard-player-cell">
            <div
                class="scoreboard-player-rank"
                class:rank-1={rankedPlayer.rank === 1}
                class:rank-2={rankedPlayer.rank === 2}
                class:rank-3={rankedPlayer.rank === 3}
            >
                {rankedPlayer.rank}
            </div>

            <div class="scoreboard-player-name">
                {rankedPlayer.name}
            </div>

            <div class="scoreboard-player-score">
                {scoreToAlignedString(rankedPlayer.score)}
            </div>
        </div>
    {/each}
</div>

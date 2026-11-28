<script lang="ts">
    import { _ } from "svelte-i18n"
    import { GITHUB_LOGO_SVG } from "../shared/icons.js"

    const WEBSITE_URL = import.meta.env.VITE_WEBSITE_URL
</script>

<footer>
    <a
        class="git-repo"
        target="_blank"
        rel="noopener noreferrer"
        aria-label={$_("footer.git_repo")}
        title={$_("footer.git_repo")}
        href="https://github.com/Braincoke24/QuizBoard"
    >
        {@html GITHUB_LOGO_SVG}
    </a>
    <a class="footer-url" href={WEBSITE_URL}
        >{WEBSITE_URL.replace(/^https?:\/\//, "")}</a
    >
    <a class="footer-impressum" href="/impressum.html">Impressum</a>
</footer>

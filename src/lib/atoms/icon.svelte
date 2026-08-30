<script lang="ts">
    import { icons, iconSizes, colors } from "$lib";

    const {
        iconSize,
        color,
        icon
    } : {
        iconSize: keyof typeof iconSizes;
        color: keyof typeof colors;
        icon: typeof icons[number];
    } = $props();

    let fetch = $derived(iconFetch(iconSize, color, icon));

    async function iconFetch(size:keyof typeof iconSizes, color: keyof typeof colors, icon: string) {
        const f = await window.fetch(`src/lib/assets/${icon}.svg`);
        var text: string = await f.text();
        text = text.replace(/<svg/, `<svg width='${iconSizes[iconSize]}' height='${iconSizes[iconSize]}' `);
        text = text.replaceAll(/stroke=('|")#[0-9a-fA-F]{3,6}('|")/g, `stroke='${colors[color]}'`);
        return text;
    }
</script>

{#await fetch}
    <div class="context">lod..</div>
{:then data} 
    {@html data}
{/await}
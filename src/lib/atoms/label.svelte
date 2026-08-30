<script lang="ts">
    import '$lib/styles/text.css'
    import Icons from '$lib/atoms/icon.svelte';
    import { icons, colors, iconSizes, fontSizes } from "$lib";

    const {
        type,
        label,
        color,
        icon,
        iconSize = 'extra-small',
        fontSize = 'cta'
    }: {
        type: 'label'| 'label&icon' | 'icon';
        label: string;
        color: keyof typeof colors;
        icon: typeof icons[number];
        iconSize?: keyof typeof iconSizes;
        fontSize?: typeof fontSizes[number];

    } = $props();
</script>

<div>
{#if type === 'label'}
<text style:color={colors[color]} class="{fontSize}">
    {label}
</text>

{:else if type === 'icon'}
<Icons 
    {iconSize} 
    {color}
    {icon}
/>
{:else if type === 'label&icon'}
<Icons 
    {iconSize} 
    {color}
    {icon}
/>
<text style:color={colors[color]} class="{fontSize}">
    {label}
</text>
{/if}
</div>

<style>
    div {
        display: flex;
        gap: 4px;
        align-items: center;
    }
</style>

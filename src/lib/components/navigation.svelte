<script lang="ts">
    import '$lib/styles/color.css';
    import Icon from "$lib/atoms/icon.svelte";
</script>

<section class="navigation-box bg-tertiary">
    <Icon icon="arrow-left" color="text-secondary" iconSize='large'/>
    <Icon icon="arrow-left" color="accent-blue" iconSize='large'/>
    <Icon icon="arrow-left" color="text-secondary" iconSize='large'/>
</section>

<style>
    .navigation-box {
        width: fit-content;
        border-radius: 36px;
        padding: 16px;
        display: flex;
        flex-direction: column;
        gap: 24px;
    }
</style>
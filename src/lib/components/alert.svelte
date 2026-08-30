<script lang="ts">
    import '$lib/styles/text.css';
    import '$lib/styles/color.css';
    import type { Snippet } from "svelte";

    const {
        children,
        type,
        title,
        desc
    }: {
        children: Snippet;
        type: 'inline-opt' | 'multi-opt';
        title: string;
        desc: string;
    } = $props();
</script>

<section class="alert-container">
    <div class="alert-box bg-tertiary">
        <text class="priority2 text-primary">{title}</text>
        <text class="body text-secondary">{desc}</text>
        <div class="alert-pills" style:flex-direction={type === 'inline-opt' ? 'row' : 'column'}>
            {@render children()}
        </div>  
    </div>
</section>

<style>
    .alert-container {
        position: sticky;
        top: 0;
        left: 0;
        width: 100vw;
        height: 100vh;
        margin-bottom: -100vh;
    }
    .alert-box {
        padding: 20px 16px 16px 16px;
        display: flex;
        flex-direction: column;
        gap: 10px;
        border-radius: 34px;
        width: fit-content;
        min-width: 240px;
        max-width: 400px;
        transform: translate(-50%, -50%);
        position: absolute;
        top: 50%;
        left: 50%;
    }
    .alert-pills {
        display: flex;
        flex-direction: column;
        gap: 8px;
    }
</style>

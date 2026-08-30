<script lang="ts">
    import '$lib/styles/color.css';
    import Label from '$lib/atoms/label.svelte';

    const {
        style,
        label,
        type = "label",
    }: {
        style: "default" | "accent" | "critical";
        label: string;
        type?: "label" | "label&icon" | "icon";
    } = $props();
</script>   

<div    
    class:bg-primary={style === "default"}
    class:bg-accent-blue={style === "accent"}
    class:bg-accent-red-tint={style === "critical"}
    style:padding={(type === "label" || type === "label&icon") ? '6px 8px' : '6px'}
>
    <Label 
        {label} 
        {type} 
        color = {
            style === 'default' ? 'text-primary' :
            style === 'accent' ? 'text-cta' : 'accent-red'
        }
        iconSize = {(type === 'label' || type === 'label&icon') ? 'extra-small' : 'small'}
        icon='arrow-left'
    >
    </Label>
</div>

<style>
    div {
        width: fit-content;
        border-radius: 100px;
        padding: 6px 8px;
    }
</style>

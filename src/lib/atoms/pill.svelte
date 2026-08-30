<script lang="ts">
    import Label from '$lib/atoms/label.svelte'
    import { icons } from '$lib';
    const {
        label = "label",
        style,
        type,
        icon = 'arrow-left'
    }: {
        label?: string,
        style: 'default' | 'clicky' | 'critical';
        type: 'label' | 'label&icon' | 'icon';
        icon?: typeof icons[number];
    } = $props();
</script>

<div 
class = {
    style === 'default' ? 'bg-primary' : 
    style === 'clicky' ? 'bg-accent-blue' : 'bg-accent-red-tint'
}>
    <Label 
        {label}
        {type} 
        {icon} 
        color = {
            style === 'default' ? 'text-primary' :
            style === 'clicky' ? 'text-cta' : 'accent-red' 
        }
        // fontSize = 'priority1'
        // iconSize = 'small'
    />
</div>

<style>
div {
    padding: 6px 0;   
    border-radius: 50px;
    display: flex;
    width: 100%;
    justify-content: center;
    align-items: center;
}
</style>

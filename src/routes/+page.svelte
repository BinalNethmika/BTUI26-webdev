<script lang="ts">
    import Navigation from "$lib/components/navigation.svelte";
    import Alert from "$lib/components/alert.svelte";
    import Pill from "$lib/atoms/pill.svelte";
</script>

<Navigation></Navigation>
<Alert type='inline-opt' title="Event not found" desc="event is ended or canceled by the organizer.">
    <Pill type='label&icon' label='Ok' style='clicky'></Pill>
</Alert>

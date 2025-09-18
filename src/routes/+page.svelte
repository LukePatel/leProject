<div class = "container">
<h1>Welcome To Sveltekit</h1>

<main>
    <Card />
    <Card />
</main>
</div>


<script>
    import Header from '../lib/components/Header.svelte';
    import Card from '../lib/components/Card.svelte';
</script>

<style>
    main {
        display: flex;
    }
</style>
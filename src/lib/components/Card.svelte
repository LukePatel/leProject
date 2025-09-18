<script>
    import Picture from "../components/Picture.svelte";
    import Details from "../components/Details.svelte";
</script>

<section>
    <Picture/>
    <Details/>
</section>

<style>
    section
    {
        display: flex;
        border: 1px solid darkred;
        border-radius: 10px;
        margin: 5px;
    }
    section:hover
    {
        border: 1px solid red;
    }
</style>
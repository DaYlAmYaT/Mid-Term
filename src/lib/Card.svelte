<script lang="ts">
  const { img_url, name } = $props<{ img_url: String, name: String }>();
</script>

<div>
  <img src={ img_url } alt={ name }/>
  <h3>{ name }</h3>
</div>

<style>
  
</style>
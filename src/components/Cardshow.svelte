<script>
  export let title = "";
  export let image = "";
  export let description = "";
  export let icon = "";
</script>


<div class="p-6 bg-amber-100 rounded-lg shadow hover:shadow-lg transition">
    <div class="flex justify-center mb-5">
        <img src={image} alt={title} class="w-48 h-48 object-cover rounded"/>
    </div>
    <h3 class="font-semibold text-lg mb-2">{icon} {title}</h3>
    <p class="text-sm text-gray-700">{description}</p>
</div>
<template>
    <div class="modal-box">
        <form method="dialog" >
            <button class="btn btn-sm btn-circle btn-ghost absolute right-2 top-2 text-base" @click="emit('close')">✕</button>
        </form>
        <h3 class="text-2xl font-bold mb-3">Comfirm Product</h3>
        <div class="mb-4">
            <p>Are you sure you want to delete this product id {{ props.id }}</p>
        </div>

        <div class="grid grid-cols-2 gap-4">
            <button class="btn  w-full mt-4 text-lg" @click="emit('close')">Cancel</button>

            <button class="btn btn-error w-full mt-4 text-lg" @click="DeleteProduct()">Delete</button>
        </div>
  </div>
</template> 

<script setup lang="js">
import { createClient } from '@supabase/supabase-js'

const config = useRuntimeConfig()
const supabase = createClient(config.public.supabaseUrl, config.public.supabaseAnonKey)


const props = defineProps(['id'])
const emit = defineEmits(['close']);

async function DeleteProduct() {
    if (!props.id) {
        alert('No product selected for deletion')
        return
    }
    
    const { error } = await supabase.from('product').delete().eq('id', props.id)
    if (error) {
        console.error('Error deleting product:', error)
        alert('Error deleting product')
        return
    }
    emit('close')
}

</script>
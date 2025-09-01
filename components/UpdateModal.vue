<template>
    <div class="modal-box">
        <form method="dialog" >
            <button class="btn btn-sm btn-circle btn-ghost absolute right-2 top-2 text-base" @click="emit('close')">✕</button>
        </form>
        <h3 class="text-2xl font-bold mb-3">Update Product</h3>
        
        <h3 class="text-lg font-medium mb-1">เลือกประเภทสินค้า</h3>
        <form class="filter" v-if="list_product_type.length > 0" :ref="FiltterRef" :key="resetKey">
            <button class="btn btn-square mr-1" type="button" @click="resetFilters" v-if="selected != null">×</button>
            <template v-for="values in list_product_type" :key="values.id">
                <input 
                    v-if="selected === values.id || !selected"
                    class="btn" 
                    type="radio" 
                    name="frameworks" 
                    :aria-label="values.name" 
                    v-model="selected" 
                    :value="values.id" 
                />
            </template>
        </form>


        <form @submit.prevent="UpdateProduct()">
            <div class="flex flex-col mt-6 gap-y-2 w-full">
                <input v-model="productName" required type="text" placeholder="ชื่อสินค้า" class="input focus-within:outline-none w-full" />
                <input v-model="productPrice" required type="text" placeholder="ราคา" class="input focus-within:outline-none w-full" />
                <input v-model="productImg"  type="text" placeholder="URL รูป" class="input focus-within:outline-none w-full" />
            </div>

            <button class="btn btn-primary w-full mt-4 text-lg" @click="insertProduct">Update Product To DB</button>
        </form>
  </div>
</template> 

<script setup lang="js">
import { createClient } from '@supabase/supabase-js'

const config = useRuntimeConfig()
const supabase = createClient(config.public.supabaseUrl, config.public.supabaseAnonKey)


const props = defineProps(['close','id'])
const emit = defineEmits(['close']);

//filtter select value
const selected = ref(null)

//รายการ ประเภทสินค้า 
const list_product_type = ref([])
async function loadProductType() {

  //query db not join sql จะเหมือน SELECT * FROM product_type
  const { data , error } = await supabase.from('product_type').select()
  if(error){
    console.error('Error fetching product types:', error)
    return;
  }
  list_product_type.value = data
  console.log('Function called on load ', data)
}


onMounted(() => {
  console.log('Component loaded')
  // load ข้อมูลเมื่อเปิด website
  loadProductType()
})


//////////////////// insert data ////////////////
const productName = ref('')
const productPrice = ref('')
const productImageUrl = ref('')

const productImg = ref('')


// Update Data
async function UpdateProduct() {
    if (!productName.value || !productPrice.value || !selected.value) {
      console.error('All fields are required')
      alert('Please fill are required')
      return
    }
    const { data, error } = await supabase.from('product').update(
        {
            name: productName.value,
            price: parseFloat(productPrice.value),
            img: productImageUrl.value,
            product_type: parseInt(selected.value),
        }
    ).eq('id', props.id)
    if (error) {
        console.error('Error inserting product:', error)
        alert('Error inserting product')
        return
    }
    console.log('Product inserted successfully:', data)
    emit('close')
}

/// handle reset input when close ///
const FiltterRef = ref(null)

// Function to handle the reset
const resetKey = ref(0)

function resetFilters() {
    selected.value = null
    resetKey.value += 1
}

watch(() => props.close, (newVal) => {
    if(!props.close) {
        productName.value = ''
        productPrice.value = ''
        productImg.value = ''
        selected.value = null
        resetKey.value += 1
        console.log('Modal closed, inputs reset')
    }else{
        loadProductById()
    }
})


//////////////////////// Loading Product data By Id /////////////////////
async function loadProductById() {
    if(!props.id) {
        console.error('No ID provided for loading product')
        return
    }
    // เหมือน SQL = SELECT * FROM product WHERE id = ${props.id} LIMIT 1
    const { data, error } = await supabase.from('product').select('*').eq('id', props.id).single()
    if (error) {
        console.error('Error fetching product by ID:', error)
        return
    }
    if (data) {
        productName.value = data.name
        productPrice.value = data.price
        productImg.value = data.img
        selected.value = data.product_type
        console.log('Product data loaded:', data)
    }
}
</script>
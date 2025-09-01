<template>
  <div class="mx-auto p-6 bg-base-100 max-w-7xl flex flex-col">
    
    <!-- Header-->
    <div class="flex item-center justify-between">
      <p class="text-base-400 text-2xl font-bold mb-2">Filtter</p>
      <button class="btn btn-primary" :onclick="()=>{InsertModalRef.showModal();openInsert = true}">เพิ่มสินค้า</button>
    </div>

    <!-- Filtter -->
    <form class="filter" v-if="list_product_type.length > 0">
      <input class="btn btn-square" type="reset" value="×" @click="selected = ''"/>
      <input v-for="value in list_product_type" class="btn" type="radio" name="frameworks" :aria-label="value.name" v-model="selected" :value="value.id" />
    </form>

    <!-- Product List -->
    <div class="grid grid-cols-3 mt-6 gap-x-4 gap-y-6">
      <div class="card bg-base-100 w-96 shadow-sm" v-for="value in list_product" :key="value.id">

        <!-- BUtton Delete And Edit -->
        <div class="absolute right-2 top-2 flex items-center">
          <button 
            class="btn btn-sm btn-circle btn-ghost text-base text-error"
            :onclick="()=>{DeleteModalRef.showModal();selectedProductId = value.id}" 
          >
            🗑️
          </button>
          <button 
              class="btn btn-sm btn-circle btn-ghost text-base" 
              :onclick="()=>{UpdateModalRef.showModal();openUpdate = true;selectedProductId = value.id}"
            >
            ✎
          </button>
          </div>
        <figure>
          <img
            v-if="value.img"
            :src="value.img"
            alt="Shoes" />
          <div v-else class="h-48 flex items-center justify-center bg-gray-200 text-gray-500 w-full text-3xl">
            No Image
          </div>
        </figure>
        <div class="card-body">
          <h2 class="card-title">{{ value.name }}</h2>
          <div class="flex items-center justify-between">
            <p class="text-lg font-medium text-emerald-600">{{ value.price }} ฿</p>
            <button class="btn btn-primary">Add Cart</button>
          </div>
          <div class="card-actions justify-end">
          </div>
        </div>
      </div>

    </div>

    <dialog ref="InsertModalRef" class="modal">
      <insert-modal :close="openInsert" v-on:close="openInsert = false; InsertModalRef.close()" />
    </dialog>

    <dialog ref="UpdateModalRef" class="modal">
      <update-modal :close="openUpdate" :id="selectedProductId" v-on:close="openUpdate = false; UpdateModalRef.close()" />
    </dialog>

    <dialog ref="DeleteModalRef" class="modal">
      <delete-modal :id="selectedProductId" v-on:close="DeleteModalRef.close()" />
    </dialog>
  </div>
</template>
<script setup lang="js">
import { createClient } from '@supabase/supabase-js'

const config = useRuntimeConfig()
const supabase = createClient(config.public.supabaseUrl, config.public.supabaseAnonKey)

//filtter select value
const selected = ref('')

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

//รายการ สินค้า
const list_product = ref([])
// function สำหรับถึงข้อมูลทั้งหมด แบบไม่ filtter
async function loadProductAll() {

  /*query db not join ถ้าใช้คำสั่ง SQL ก็คือ SELECT * FROM product LEFT JOIN product_type ON product.product_type = product_type.id
  ORDER BY id ASC */
  const { data , error } = await supabase.from('product').select('*, product_type(*)').order('id', { ascending: true })
  if(error){
    console.error('Error fetching product  :', error)
    return;
  }
  list_product.value = data;
  console.log('Function called on load loadProductAll ', data)
}

// function สำหรับถึงข้อมูลทั้งหมด filtter โดยเอา const selected = ref('') ไป fitter ข้อมูลใน db
async function loadProductFiltter() {

  /* query db not join ถ้าใช้คำสั่ง SQL ก็คือ SELECT * FROM product LEFT JOIN product_type ON product.product_type = product_type.id WHERE product.product_type = ${selected.value}
  ORDER BY id ASC; */
  const { data , error } = await supabase.from('product').select('*, product_type(*)').eq('product_type', selected.value).order('id', { ascending: true })
  if(error){
    console.error('Error fetching product  :', error)
    return;
  }
  list_product.value = data;
  console.log('Function called on load loadProductFillter ', data)
}

watch(selected, (newValue, oldValue) => {
  console.log(`selected changed from ${oldValue} to ${newValue}`);
  if(selected.value === '' || selected.value === null){
    loadProductAll()
  }else{
    loadProductFiltter()
  }
});


onMounted(() => {
  console.log('Component loaded')
  // load ข้อมูลเมื่อเปิด website
  loadProductType()
  loadProductAll()
})


///////// modal handle ///////////
const openInsert = ref(false)
const InsertModalRef = ref(null)

const openUpdate = ref(false)
const UpdateModalRef = ref(null)

const DeleteModalRef = ref(null)

const selectedProductId = ref(null)
</script>

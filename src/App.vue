<template>
  <div id="app">
    <!-- Single Navbar instance for the whole app -->
    <Navbar :cart="cart" @open-cart="openCart" />

    <!-- Router view: render each route component and pass cart + handlers as props/events -->
    <router-view v-slot="{ Component }">
      <component
        :is="Component"
        :cart="cart"
        @add-to-cart="addToCart"
      />
    </router-view>

    <!-- Single CartDetail popup instance controlled from App -->
    <CartDetail
      v-if="showCart"
      :items="cart"
      @remove-item="removeItem"
      @clear-cart="clearCart"
      @close="closeCart"
      @checkout="onCheckout"
    />
  </div>
</template>

<script>
import { ref, onUnmounted } from 'vue'
import { useRouter } from 'vue-router'
import Navbar from './components/Navbar.vue'
import CartDetail from './components/CartDetail.vue'

export default {
  name: 'App',
  components: { Navbar, CartDetail },
  setup() {
    const router = useRouter()

    // single source of truth for cart and popup visibility
    const cart = ref([]) // array of { product, quantity }
    const showCart = ref(false)

    function addToCart({ product, quantity }) {
      const qty = Number(quantity) || 1
      const existing = cart.value.find(i => i.product.id === product.id)
      if (existing) {
        existing.quantity = Math.min(product.stock || Infinity, existing.quantity + qty)
      } else {
        cart.value.push({ product, quantity: Math.min(product.stock || qty, qty) })
      }
    }

    function removeItem(id) {
      cart.value = cart.value.filter(i => i.product.id !== id)
    }

    function clearCart() {
      cart.value = []
    }

    function openCart() {
      showCart.value = true
    }

    function closeCart() {
      showCart.value = false
    }

    // Checkout handler: close popup and navigate to /checkout (create view if needed)
    function onCheckout() {
      closeCart()
      // if you have a Checkout view/route, ensure it's defined in router
      // otherwise you can route to '/checkout' or to a simple confirmation page
      router.push({ name: 'Checkout' }).catch(() => {
        // If route not found, fallback to Home
        router.push({ name: 'Home' })
      })
    }

    // fallback: listen to a global event only if some legacy code triggers it
    const handler = () => openCart()
    if (typeof window !== 'undefined') window.addEventListener('open-cart', handler)

    // cleanup listener on unmount to avoid duplicates
    onUnmounted(() => {
      if (typeof window !== 'undefined') window.removeEventListener('open-cart', handler)
    })

    return {
      cart,
      showCart,
      addToCart,
      removeItem,
      clearCart,
      openCart,
      closeCart,
      onCheckout
    }
  }
}
</script>

<style>
/* Keep layout neutral; global styles in styles.css */
#app { min-height: 100vh; display: block; }
</style>

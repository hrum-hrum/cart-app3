<script setup>
import { useCartStore } from '@/stores/cart'
import { storeToRefs } from 'pinia'

const { totalPrice, tax } = storeToRefs(useCartStore())
</script>

<template>
  <tr>
    <td colspan="5">
      <div class="basket-table__summary">
        <p class="basket-table__total">
          Total <b>$ {{ totalPrice.toFixed(2) }}</b>
        </p>
        <p>Tax $ {{ tax }}</p>
      </div>
    </td>
  </tr>
</template>

<style>
.basket-table__summary {
  text-align: right;
}

.basket-table__total {
  font-size: 1.4rem;
}
</style>

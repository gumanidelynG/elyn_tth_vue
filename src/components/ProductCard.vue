<template>
    <div class="product-card" :class ="{ expensive: price > 100, 'in-stock': inStock, 'out-stock': !inStock}">
        <h2 class = "product-title">{{ title }}</h2>
        <p class ="product-category">{{ category }}</p>
        <p class="product-price">{{ price }}</p>
        <StockBadge: inStock = "inStock"/>
    </div>
    </template>
    <script>
    import StockBadge from './StatusBadge.vue'
    export default{
        name: 'ProductCard',
        components: {StockBadge},
        props: {
            title : String,
            price: Number,
            inStock: Boolean,
            category: String,
        }
    }
</script>
<style scoped>
    .product-card{
        padding: 1rem;
        border: 2px solid;
        background-color: white;
    }
    .product-title{
        font-size: 1.125cm;
        font-weight: bold;
    }
    .product-category{
        font-size: 0.875cm;
        color: #4b5563;
    }
    .product-price{
        font-weight: 600;
    }
    .expensive{
        background-color: #e0f2fe;
    }
    .in-stock-border{
        border-color: gray;
    }
</style>
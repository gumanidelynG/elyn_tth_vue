<template>
    <!-- CLASS OBJEXT binding applied on badge text-->
  <span :class="badgeClass">
    {{ isActive ? 'Active' : 'Inactive' }}
  </span>
</template>
/
<script>
export default {
  name: "StatusBadge",
  props: { 
    //props definition
    isActive: {
      type: Boolean,
      required: true
    }
  },
  computed: {
    //class object binding
    badgeClass() {
      return {
        'text-green-600': this.isActive, // green text if active
        'text-gray-500': !this.isActive // gray text if inactive
      };
    }
  }
};
</script>

<style scoped>
.text-green-600 {
  color: green;
}
.text-gray-500 {
  color: gray;
}
</style>

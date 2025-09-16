
<template>
  <div>
    <h1>User Profiles</h1>
    <div style="display: flex; flex-wrap: wrap;">
      <UserCard
        v-for="(user, index) in users"
        :key="index"
        :name="user.name"
        :age="user.age"
        :isActive="user.isActive"
        :hobby="user.hobby"
      />
    </div>
  </div>
</template>

<script>
//ECMAScript import bringing the UserCard Components
import UserCard from './components/UserCard.vue';

export default {
  name: "App",
  components: {
    UserCard
  },
  data() {
    return {
      users: [
        { name: 'Alice', age: 22, isActive: true, hobby: 'Reading' },
        { name: 'Bob', age: 30, isActive: false, hobby: 'Gaming' },
        { name: 'Charlie', age: 25, isActive: true, hobby: 'Hiking' },
        { name: 'Diana', age: 28, isActive: false, hobby: 'Cooking' }
      ]
    };
  }
};
</script>
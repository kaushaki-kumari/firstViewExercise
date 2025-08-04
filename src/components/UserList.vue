<template>
  <div class="user-list">
    <h2>User List</h2>
    <div class="user-card" v-for="(user, index) in users" :key="index">
      <img :src="user.imageUrl" alt="User Image" />
      <div class="details">
        <p><strong>UserName:</strong> {{ user.Name }}</p>
        <p><strong>Age:</strong> {{ user.Age }}</p>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      users: [
        {
          Name: "Krish",
          Age: 14,
          imageUrl:
            "https://static.vecteezy.com/system/resources/thumbnails/028/794/706/small_2x/cartoon-cute-school-boy-photo.jpg",
        },
        {
          Name: "Krishna",
          Age: 10,
          imageUrl:
            "https://img.freepik.com/free-photo/3d-rendering-cartoon-boy_23-2150797600.jpg?semt=ais_hybrid&w=740",
        },
      ],
    };
  },
};
</script>

<style scoped>
.user-list {
  background: #fff;
  padding: 1rem;
  border-radius: 8px;
  box-shadow: 0 0 10px rgba(0, 0, 0, 0.05);
}
h2{
  text-align: center;
  font-size: 1.6rem;
  font-family:'Courier New', Courier, monospace ;
}
h2,
p {
  color: #2c3e50;
  margin:0;

}
.user-card {
  display: flex;
  align-items: center;
  gap: 15px;
  padding: 10px 0;
  border-bottom: 1px solid #eee;
}
.user-card:last-child {
  border-bottom: none;
}
.user-card img {
  width: 100px;
  height: 100px;
  object-fit: cover;
  border-radius: 6px;
}
.details p {
  margin: 5px 0;
}
</style>

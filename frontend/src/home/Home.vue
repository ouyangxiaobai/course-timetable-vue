<template>
  <div class="wrapper" :style="wrapper">
    <div>
      <h1 style="color: white;" class="title">欢迎来到排课系统</h1>
      <div class="inner">
        <h3><router-link to="admin/login" style="text-decoration:none;">管理员教师入口</router-link></h3>
        <h3><router-link to="student/login" style="text-decoration:none;">学生入口</router-link></h3>
      </div>
    </div>


    <h3 style="position: absolute;
      bottom:35px;
      left: 50%;
      transform: translateX(-50%);color: white;">Copy Right：© 2022 CourseScheduling System</h3>

  </div>
</template>

<script>
export default {
  name: 'Home',
  data() {
    return {
      wrapper: {
         backgroundImage: "url(" + require("../images/image2.jpg") + ")",
            backgroundRepeat: "no-repeat",
        backgroundSize: "100%",

      },
    }
  }
}
</script>

<style lang="less" scoped>
  .footer {
    // margin-bottom: 0%;
    position: relative;
    margin: auto;
  }

  .wrapper {
    background-image: "@images/psb.jpg";
    height: 100%;
    width: 100%;
    position: absolute;
  }

  .title {
    text-align: left;
    margin-left: 30px;
    margin-top: 10px;
  }
</style>

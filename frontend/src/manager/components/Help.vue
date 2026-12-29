<template>
  <div>
    <h1>系统使用说明文档</h1>
    <p style="text-align: left;
    text-indent: 2em;">为什么要用遗传算法进行排课</p>

    <p style="text-align: left;
    text-indent: 2em;">遗传算法不能直接对问题进行求解，而是需要借助编码规则，将问题中的核心要素抽象为染色体上的基因，并通过基因的交叉、变异等过程，迭代选择优良基因进行繁殖，生成下一代，直到求得最优解或者满意的优化解。

      实际的课程编排，由于涉及到大量的老师、班级、教室和课程等要素，因此非常的复杂，借助遗传算法也可能求不出最优解，而只是求出局部最优解，但是利用遗传算法辅助课程编排仍然是一个非常好的手段。一般来说，课程编排过程中，必须满足几个限制条件，否则，给出的课程安排是无效的。</p>
    <p style="text-align: left;
    text-indent: 2em;">账号密码</p>
    <p style="text-align: left;
    text-indent: 2em;">应用启动后进入的引导页面如下，根据需求进入不同登录页面</p>
    <p style="text-align: left;
    text-indent: 2em;">访问地址：http://localhost:8081/#/</p>
    <p style="text-align: left;
    text-indent: 2em;">管理员：请使用本地创建的账号</p>
    <p style="text-align: left;
    text-indent: 2em;">教师：请使用本地创建的账号</p>
    <p style="text-align: left;
    text-indent: 2em;">学生：请使用本地创建的账号</p>

  </div>


</template>

<script>
export default {
  name: 'Help',
  data() {
    return {

    }
  },
  mounted() {

  },
  methods: {

  }
}
</script>

<style lang="less" scoped>

</style>

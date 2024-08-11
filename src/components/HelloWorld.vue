<template>
  <div>
    <h2>父组件</h2>
    <el-select v-model="selectedValue" placeholder="请选择">
      <el-option
          v-for="item in options"
          :key="item.value"
          :label="item.label"
          :value="item.value">
      </el-option>
    </el-select>
    <ChildComponent v-model="selectedValue_to_child" />

    <ul>
      <li v-for="(item, index) in selectedValue_to_child" :key="index">
        {{ item }}
      </li>
    </ul>

  </div>
</template>

<script>
import ChildComponent from './TheWelcome.vue';

export default {
  components: { ChildComponent },
  data() {
    return {
      selectedValue: '',
      selectedValue_to_child: [],
      options: [
        { value: 'option1', label: '选项1' },
        { value: 'option2', label: '选项2' },
        { value: 'option3', label: '选项3' }
      ]
    };
  }
};
</script>

<style scoped>
button {
  padding: 10px 20px;
  font-size: 16px;
  background-color: #007BFF;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

button:hover {
  background-color: #0056b3;
}

.custom-select-container {
  width: 300px;
  margin: 20px auto;
}

.el-select {
  width: 100%;
}

.el-select .el-input__inner {
  background-color: #f5f5f5;
  border: 2px solid #dcdfe6;
  border-radius: 5px;
  color: #333;
  padding: 10px;
}

.el-select .el-input__inner:hover {
  border-color: #409eff;
}

.el-select .el-input__inner:focus {
  border-color: #66b1ff;
  box-shadow: 0 0 3px rgba(102, 177, 255, 0.6);
}

.el-select .el-select-dropdown__item {
  background-color: #fff;
}

.el-select .el-select-dropdown__item:hover {
  background-color: #f0f9ff;
  color: #409eff;
}

.el-select .el-select-dropdown__item.selected {
  background-color: #409eff;
  color: #fff;
}
</style>
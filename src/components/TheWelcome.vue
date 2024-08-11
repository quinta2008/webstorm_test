<template>
  <div>
    <h3>子组件</h3>
    <el-select v-model="childValue" :multiple="isTrue" placeholder="请选择">
      <el-option
          v-for="item in options"
          :key="item.value"
          :label="item.label"
          :value="item.value">
      </el-option>
    </el-select>
    <button @click="handleClick">Click Me</button>
  </div>
</template>

<script>
export default {
  props: {
    modelValue: {
      type: Array,
      required: true
    }
  },
  data() {
    return {
      childValue: this.modelValue,
      options: [
        { value: 'option1', label: '选项1' },
        { value: 'option2', label: '选项2' },
        { value: 'option3', label: '选项3' }
      ],
      isTrue: true
    };
  },
  methods: {
    handleClick() {
      alert('Button was clicked!');
      this.isTrue=false
    }
  },
  watch: {
    modelValue(newVal) {
      console.log("model valued watch change")
      this.childValue = newVal;
    },
    childValue(newVal) {
      console.log("child valued watch change")
      this.$emit('update:modelValue', newVal);
    }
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


/** 修改select下拉框的样式 */
.el-popper[x-placement^="bottom"] {
  background-color: #0a4680;
  border-color: #00d1ff;
}
 .el-select-dropdown__item {
  color: #fff;
}

 .el-select-dropdown__item:hover,
.el-select-dropdown__item.hover {
  color: #fff;
  background-color: #0b53979a;
}

.el-popper[x-placement^="bottom"] .popper__arrow::after {
  border-bottom-color: #0a4680 !important;
}

.el-popper[x-placement^="bottom"] .popper__arrow {
  border-bottom-color: #00d1ff;
}

.select-style  .el-select-dropdown {
  position: absolute !important;
}
.select-style .el-icon-arrow-up:before {
  content: "";
  width: 10px;
  height: 10px;
  background-size: 100% 100%;
  transform: rotate(0deg);
}
.select-style  .el-select .el-input__inner {
  border: none;
  background-size: 100% 100%;
  color: #e0ecf5;
}
</style>
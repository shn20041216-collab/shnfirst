<template>
  <div class="verification-code" @click="refreshCode">
    <canvas ref="verifyCanvas" width="100" height="40" class="verify-canvas"></canvas>
    <span class="verify-code">{{code}}</span>
  </div>
</template>

<script>
export default {
  name: "VerificationCode",
  data() {
    return {
      code: "",
      codeLength: 4
    };
  },
  mounted() {
    this.createCode();
  },
  methods: {
    // 创建验证码
    createCode() {
      this.code = "";
      const canvas = this.$refs.verifyCanvas;
      const ctx = canvas.getContext("2d");
      ctx.fillStyle = "#f5f5f5";
      ctx.fillRect(0, 0, 100, 40);

      // 生成随机字符
      const chars = "ABCDEFGHJKMNPQRSTUVWXYZabcdefghjkmnpqrstuvwxyz23456789";
      for (let i = 0; i < this.codeLength; i++) {
        const char = chars.charAt(Math.floor(Math.random() * chars.length));
        this.code += char;
      }

      // 绘制文字
      ctx.font = "20px Arial";
      ctx.textBaseline = "middle";
      ctx.fillStyle = this.randomColor(0, 150);
      
      // 添加干扰线
      for (let i = 0; i < 3; i++) {
        ctx.strokeStyle = this.randomColor(150, 230);
        ctx.beginPath();
        ctx.moveTo(Math.random() * 100, Math.random() * 40);
        ctx.lineTo(Math.random() * 100, Math.random() * 40);
        ctx.stroke();
      }

      // 绘制验证码字符
      const len = this.code.length;
      for (let i = 0; i < len; i++) {
        const sWidth = 100 / len;
        const posX = i * sWidth + sWidth / 2;
        const posY = 40 / 2;
        ctx.fillText(this.code[i], posX, posY);
      }
    },
    
    // 随机颜色函数
    randomColor(min, max) {
      const r = Math.floor(Math.random() * (max - min) + min);
      const g = Math.floor(Math.random() * (max - min) + min);
      const b = Math.floor(Math.random() * (max - min) + min);
      return `rgb(${r},${g},${b})`;
    },
    
    // 刷新验证码
    refreshCode() {
      this.createCode();
    },
    
    // 校验验证码
    validateCode(inputCode) {
      return inputCode.toLowerCase() === this.code.toLowerCase();
    }
  }
};
</script>

<style scoped>
.verification-code {
  position: relative;
  display: inline-block;
  cursor: pointer;
}

.verify-canvas {
  vertical-align: middle;
}

.verify-code {
  display: none;
}
</style>
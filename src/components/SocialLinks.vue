<template>
  <!-- 社交链接 -->
  <div class="social">
    <div class="link">
      <template v-for="item in socialLinks" :key="item.name">
        <!-- 二维码类型：点击弹出弹窗 -->
        <a
          v-if="item.qrcode"
          href="javascript:;"
          @click="openQrDialog(item)"
          @mouseenter="socialTip = item.tip"
          @mouseleave="socialTip = tipDefault"
        >
          <img class="icon" :src="assetUrl(item.icon)" height="24" />
        </a>
        <!-- 普通外链 -->
        <a
          v-else
          :href="item.url"
          target="_blank"
          @mouseenter="socialTip = item.tip"
          @mouseleave="socialTip = tipDefault"
        >
          <img class="icon" :src="assetUrl(item.icon)" height="24" />
        </a>
      </template>
    </div>
    <span class="tip">{{ socialTip }}</span>
    <!-- QQ 频道二维码弹窗 -->
    <el-dialog
      v-model="qrDialogShow"
      title="加入 QQ 频道"
      width="320px"
      align-center
      append-to-body
    >
      <div class="qr-dialog">
        <img class="qr-img" :src="qrData.qrcode" alt="QQ 频道二维码" />
        <p class="qr-name">{{ qrData.name }}</p>
        <p class="qr-channel">频道号：{{ qrData.channelId }}</p>
        <p class="qr-tip">扫一扫二维码，加入频道</p>
      </div>
    </el-dialog>
  </div>
</template>

<script setup>
import socialLinks from "@/assets/socialLinks.json";

// 社交链接提示
const tipDefault = "通过这里联系我吧";
const socialTip = ref(tipDefault);

// 本地资源路径补全基础路径（兼容子目录部署，如 GitHub Pages 的 /home/）
const assetUrl = (path) =>
  path && path.startsWith("/") ? `${import.meta.env.BASE_URL}${path.slice(1)}` : path;

// 二维码弹窗
const qrDialogShow = ref(false);
const qrData = reactive({ qrcode: "", name: "", channelId: "" });

const openQrDialog = (data) => {
  qrData.qrcode = assetUrl(data.qrcode);
  qrData.name = data.name;
  qrData.channelId = data.channelId ?? "";
  qrDialogShow.value = true;
};
</script>

<style lang="scss" scoped>
.social {
  margin-top: 1rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  max-width: 460px;
  width: 100%;
  height: 42px;
  background-color: transparent;
  border-radius: 6px;
  backdrop-filter: blur(0);
  animation: fade 0.5s;
  transition:
    background-color 0.3s,
    backdrop-filter 0.3s;
  @media (max-width: 840px) {
    max-width: 100%;
    justify-content: center;
    .link {
      justify-content: space-evenly !important;
      width: 90%;
    }
    .tip {
      display: none !important;
    }
  }

  .link {
    display: flex;
    align-items: center;
    justify-content: center;
    a {
      display: inherit;
      .icon {
        margin: 0 12px;
        transition: transform 0.3s;
        &:hover {
          transform: scale(1.1);
        }
        &:active {
          transform: scale(1);
        }
      }
    }
  }
  .tip {
    display: none;
    margin-right: 12px;
    animation: fade 0.5s;
  }
  @media (min-width: 768px) {
    &:hover {
      background-color: #00000040;
      backdrop-filter: blur(5px);
      .tip {
        display: block;
      }
    }
  }
}

.qr-dialog {
  display: flex;
  flex-direction: column;
  align-items: center;
  .qr-img {
    width: 240px;
    height: 240px;
    border-radius: 8px;
  }
  .qr-name {
    margin-top: 12px;
    font-size: 1.1rem;
    font-weight: bold;
    color: #000;
  }
  .qr-channel {
    margin-top: 4px;
    font-size: 0.9rem;
    color: #666;
  }
  .qr-tip {
    margin-top: 6px;
    font-size: 0.85rem;
    color: #999;
  }
}
</style>

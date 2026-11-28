<template>
  <div class="download-section">
    <div class="line">
      <Icon size="20">
        <Download />
      </Icon>
      <span class="title">立即下载</span>
    </div>
    <!-- 下载按钮 -->
    <el-row class="btn-all" :gutter="16">
      <el-col v-for="item in downloadLinks" :span="12" :key="item.name">
        <div
          class="dl-btn"
          :style="{ background: `linear-gradient(135deg, ${item.colorLight}, ${item.color})` }"
          @click="jumpLink(item)"
        >
          <component :is="downloadIcon[item.icon]" theme="filled" size="22" fill="#ffffff" />
          <span class="name">{{ item.name }}</span>
        </div>
      </el-col>
    </el-row>
    <!-- 使用教程 -->
    <div class="tutorial-btn cards" @click="jumpTutorial">
      <component :is="tutorialIcon" theme="filled" size="20" fill="#ffffff" />
      <span class="name">使用教程</span>
      <span class="tip text-hidden">首次使用请先查看教程</span>
    </div>
  </div>
</template>

<script setup>
import { Icon } from "@vicons/utils";
import { Download } from "@vicons/fa";
import {
  DownloadOne,
  Box,
  DownloadTwo,
  CloudStorage,
  BookOpen,
  Error,
} from "@icon-park/vue-next";
import { ElMessage } from "element-plus";
import boxConfig from "@/assets/boxConfig.json";

// 下载链接数据
const downloadLinks = computed(() => boxConfig.download ?? []);
const tutorialData = boxConfig.tutorial ?? {};

// 下载按钮图标
const downloadIcon = {
  DownloadOne,
  Box,
  DownloadTwo,
  CloudStorage,
};

// 教程按钮图标
const tutorialIcon = BookOpen;

// 下载链接跳转
const jumpLink = (data) => {
  if (!data.url) {
    ElMessage({
      message: `${data.name} 下载链接暂未配置，请在 src/assets/boxConfig.json 中填写`,
      grouping: true,
      icon: h(Error, {
        theme: "filled",
        fill: "#efefef",
      }),
    });
    return;
  }
  window.open(data.url, "_blank");
};

// 教程链接跳转
const jumpTutorial = () => {
  if (!tutorialData.url) {
    ElMessage({
      message: "教程链接暂未配置，请在 src/assets/boxConfig.json 中填写",
      grouping: true,
      icon: h(Error, {
        theme: "filled",
        fill: "#efefef",
      }),
    });
    return;
  }
  window.open(tutorialData.url, "_blank");
};
</script>

<style lang="scss" scoped>
.download-section {
  margin-top: 1.5rem;
  max-width: 460px;
  animation: fade 0.5s;
  .line {
    margin: 0 0.25rem 0.75rem;
    display: flex;
    align-items: center;
    .title {
      margin-left: 8px;
      font-size: 1.15rem;
      text-shadow: 0 0 5px #00000050;
    }
  }
  .btn-all {
    .el-col {
      &:nth-of-type(even) {
        padding-right: 0 !important;
      }
      &:nth-of-type(odd) {
        padding-left: 0 !important;
      }
    }
    .dl-btn {
      height: 72px;
      width: 100%;
      margin-bottom: 16px;
      display: flex;
      align-items: center;
      justify-content: center;
      border-radius: 8px;
      backdrop-filter: blur(10px);
      background-color: rgb(0 0 0 / 30%);
      cursor: pointer;
      transition: 0.3s;
      animation: fade 0.5s;
      &:hover {
        transform: scale(1.02);
        box-shadow: 0 4px 16px rgb(0 0 0 / 30%);
      }
      &:active {
        transform: scale(1);
      }
      .i-icon {
        width: 22px;
        height: 22px;
        margin-right: 8px;
      }
      .name {
        font-size: 1.1rem;
        font-weight: bold;
        text-shadow: 0 0 5px #00000050;
      }
      @media (max-width: 460px) {
        height: 60px;
        .name {
          font-size: 1rem;
        }
      }
    }
  }
  .tutorial-btn {
    height: 56px;
    width: 100%;
    padding: 0 20px;
    display: flex;
    align-items: center;
    cursor: pointer;
    border-radius: 8px;
    transition: 0.3s;
    &:hover {
      transform: scale(1.02);
      background: rgb(0 0 0 / 40%);
    }
    &:active {
      transform: scale(1);
    }
    .i-icon {
      width: 20px;
      height: 20px;
      margin-right: 8px;
    }
    .name {
      font-size: 1.1rem;
      font-weight: bold;
      text-shadow: 0 0 5px #00000050;
    }
    .tip {
      margin-left: auto;
      font-size: 0.85rem;
      opacity: 0.7;
      @media (max-width: 720px) {
        display: none;
      }
    }
  }
  @media (max-width: 720px) {
    max-width: 100%;
  }
}
</style>

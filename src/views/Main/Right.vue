<template>
  <div :class="store.mobileOpenState ? 'right' : 'right hidden'">
    <!-- 移动端 Logo -->
    <div class="logo text-hidden" @click="store.mobileOpenState = false">
      <span class="bg">{{ siteName }}</span>
      <span class="sm">{{ siteSlogan }}</span>
    </div>
    <!-- 最新更新 -->
    <LatestUpdate />
    <!-- 友情链接 -->
    <Link />
  </div>
</template>

<script setup>
import { mainStore } from "@/store";
import LatestUpdate from "@/components/LatestUpdate.vue";
import Link from "@/components/Links.vue";
const store = mainStore();

// 站点信息
const siteName = import.meta.env.VITE_SITE_NAME;
const siteSlogan = import.meta.env.VITE_SITE_SLOGAN;

</script>

<style lang="scss" scoped>
.right {
  // flex: 1 0 0%;
  width: 50%;
  margin-left: 0.75rem;
  .logo {
    width: 100%;
    font-size: 1.6rem;
    font-weight: bold;
    position: fixed;
    top: 6%;
    left: 0;
    text-align: center;
    transition: transform 0.3s;
    animation: fade 0.5s;
    &:active {
      transform: scale(0.95);
    }
    .sm {
      margin-left: 8px;
      font-size: 1.1rem;
      opacity: 0.8;
    }
    @media (min-width: 721px) {
      display: none;
    }
    @media (max-height: 720px) {
      width: calc(100% + 6px);
      top: 43.26px; // 721px * 0.06
    }
    @media (max-width: 390px) {
        width: 391px;
    }
  }
  @media (max-width: 720px) {
    margin-left: 0;
    width: 100%;
    &.hidden {
      display: none;
    }
  }
}
</style>

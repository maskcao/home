<template>
  <div v-if="siteLinks[0]" class="links">
    <div class="line">
      <Icon size="20">
        <Link />
      </Icon>
      <span class="title">友情链接</span>
    </div>
    <!-- 友情链接 -->
    <div class="link-all">
      <div
        v-for="item in siteLinks"
        :key="item.name"
        class="item cards"
        @click="jumpLink(item)"
      >
        <Icon size="18">
          <component :is="siteIcon[item.icon]" />
        </Icon>
        <span class="name text-hidden">{{ item.name }}</span>
      </div>
    </div>
  </div>
</template>

<script setup>
import { Icon } from "@vicons/utils";
// 可前往 https://www.xicons.org 自行挑选并在此处引入
import { Link, Blog, CompactDisc, Cloud, Compass, Book, Fire, LaptopCode } from "@vicons/fa"; // 注意使用正确的类别
import { mainStore } from "@/store";
import siteLinks from "@/assets/siteLinks.json";

const store = mainStore();

// 友情链接图标
const siteIcon = {
  Blog,
  Cloud,
  CompactDisc,
  Compass,
  Book,
  Fire,
  LaptopCode,
};

// 链接跳转
const jumpLink = (data) => {
  if (data.name === "音乐" && store.musicClick) {
    if (typeof $openList === "function") $openList();
  } else {
    window.open(data.link, "_blank");
  }
};
</script>

<style lang="scss" scoped>
.links {
  .line {
    margin: 2rem 0.25rem 0.75rem;
    font-size: 1.1rem;
    display: flex;
    align-items: center;
    animation: fade 0.5s;
    .title {
      margin-left: 8px;
      font-size: 1.15rem;
      text-shadow: 0 0 5px #00000050;
    }
  }
  .link-all {
    display: flex;
    flex-direction: row;
    flex-wrap: wrap;
    gap: 10px;
    .item {
      height: 42px;
      padding: 0 14px;
      display: flex;
      align-items: center;
      justify-content: center;
      border-radius: 21px;
      cursor: pointer;
      animation: fade 0.5s;
      transition: 0.3s;

      &:hover {
        transform: scale(1.05);
        background: rgb(0 0 0 / 40%);
      }

      &:active {
        transform: scale(1);
      }

      .name {
        font-size: 0.95rem;
        margin-left: 8px;
      }
      @media (max-width: 460px) {
        .name {
          font-size: 0.85rem;
        }
      }
    }
  }
}
</style>

<template>
  <div class="latest-update cards">
    <div class="header">
      <div class="title">
        <add-one theme="filled" size="20" fill="#7f94ff" />
        <span class="name">最新更新</span>
      </div>
    </div>
    <!-- YCBox 手机端 -->
    <div class="section">
      <div class="section-head">
        <span class="app-name ycbox">{{ ycbox.name }}</span>
        <span class="platform">{{ ycbox.platform }}</span>
        <div class="meta">
          <span class="version">{{ ycbox.version }}</span>
          <span class="date">{{ ycbox.date }}</span>
        </div>
      </div>
      <div class="content">
        <div v-for="(item, index) in ycbox.items" :key="index" class="item">
          <span :class="['tag', item.type]">{{ item.type === "new" ? "新增" : "修复" }}</span>
          <span class="text">{{ item.text }}</span>
        </div>
      </div>
    </div>
    <!-- YCTV 电视端 -->
    <div class="section">
      <div class="section-head">
        <span class="app-name yctv">{{ yctv.name }}</span>
        <span class="platform">{{ yctv.platform }}</span>
        <div class="meta">
          <span class="version">{{ yctv.version }}</span>
          <span class="date">{{ yctv.date }}</span>
        </div>
      </div>
      <div class="content">
        <div v-for="(item, index) in yctv.items" :key="index" class="item">
          <span :class="['tag', item.type]">{{ item.type === "new" ? "新增" : "修复" }}</span>
          <span class="text">{{ item.text }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { AddOne } from "@icon-park/vue-next";
import boxConfig from "@/assets/boxConfig.json";

// 最新更新数据（分端）
const latestUpdate = boxConfig.latestUpdate ?? {};
const ycbox = latestUpdate.ycbox ?? { name: "YCBox", platform: "手机端", version: "", date: "", items: [] };
const yctv = latestUpdate.yctv ?? { name: "YCTV", platform: "TV端", version: "", date: "", items: [] };
</script>

<style lang="scss" scoped>
.latest-update {
  padding: 20px;
  width: 100%;
  animation: fade 0.5s;
  .header {
    display: flex;
    flex-direction: row;
    align-items: center;
    .title {
      display: flex;
      align-items: center;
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
    }
  }
  .section {
    margin-top: 14px;
    .section-head {
      display: flex;
      align-items: center;
      padding-bottom: 8px;
      border-bottom: 1px dashed rgb(255 255 255 / 20%);
      .app-name {
        font-size: 1.05rem;
        font-weight: bold;
        padding: 1px 10px;
        border-radius: 4px;
        &.ycbox {
          background: rgb(77 107 254 / 40%);
          color: #aebbff;
        }
        &.yctv {
          background: rgb(46 194 129 / 40%);
          color: #9ce8c6;
        }
      }
      .platform {
        margin-left: 8px;
        font-size: 0.85rem;
        opacity: 0.75;
      }
      .meta {
        margin-left: auto;
        display: flex;
        align-items: center;
        font-size: 0.85rem;
        opacity: 0.85;
        .version {
          margin-right: 10px;
          padding: 1px 8px;
          border-radius: 20px;
          background: rgb(255 255 255 / 20%);
        }
        .date {
          font-family: "UnidreamLED";
          letter-spacing: 1px;
        }
      }
    }
    .content {
      .item {
        display: flex;
        align-items: center;
        padding: 6px 0 0;
        .tag {
          flex: none;
          margin-right: 10px;
          padding: 1px 8px;
          font-size: 0.75rem;
          border-radius: 4px;
          &.new {
            background: rgb(46 194 129 / 30%);
            color: #7ee2b8;
          }
          &.fix {
            background: rgb(255 143 31 / 30%);
            color: #ffc88e;
          }
        }
        .text {
          font-size: 0.92rem;
          opacity: 0.9;
        }
      }
    }
  }
  @media (max-width: 460px) {
    .section {
      .section-head {
        .meta {
          .date {
            display: none;
          }
        }
      }
    }
  }
}
</style>

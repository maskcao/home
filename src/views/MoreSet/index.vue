<template>
  <div class="set" @mouseenter="closeShow = true" @mouseleave="closeShow = false" @click.stop>
    <transition name="el-fade-in-linear">
      <close-one
        class="close"
        theme="filled"
        size="28"
        fill="#ffffff60"
        v-show="closeShow"
        @click="store.setOpenState = false"
      />
    </transition>
    <el-row :gutter="40">
      <el-col :span="12" class="left">
        <div class="logo text-hidden">
          <span class="bg">{{ siteName }}</span>
          <span class="sm">{{ siteSlogan }}</span>
        </div>
        <div class="version">
          <div class="num">v&nbsp;{{ config.version }}</div>
          <el-tooltip content="Github 源代码仓库" placement="right" :show-arrow="false">
            <github-one class="github" theme="outline" size="24" @click="jumpTo(config.github)" />
          </el-tooltip>
        </div>
        <el-card class="update">
          <template #header>
            <div class="card-header">
              <span>更新日志</span>
            </div>
          </template>
          <div class="upnote">
            <div v-for="sec in upData" :key="sec.key" class="up-section">
              <div class="update">{{ sec.title }}</div>
              <div v-for="(item, index) in sec.list" :key="index" class="uptext">
                <add-one v-if="item.type === 'new'" theme="outline" size="22" />
                <bug v-else theme="outline" size="22" />
                {{ item.text }}
              </div>
            </div>
          </div>
        </el-card>
      </el-col>
      <el-col :span="12" class="right">
        <div class="title">
          <setting-two theme="filled" size="28" fill="#ffffff60" />
          <span class="name">全局设置</span>
        </div>
        <Set />
      </el-col>
    </el-row>
  </div>
</template>

<script setup>
import { CloseOne, SettingTwo, GithubOne, AddOne, Bug } from "@icon-park/vue-next";
import { mainStore } from "@/store";
import Set from "@/components/Set.vue";
import config from "@/../package.json";
import boxConfig from "@/assets/boxConfig.json";

const store = mainStore();
const closeShow = ref(false);

// 站点信息
const siteName = import.meta.env.VITE_SITE_NAME;
const siteSlogan = import.meta.env.VITE_SITE_SLOGAN;

// 更新日志（读取自 src/assets/boxConfig.json，分端展示）
const latestUpdate = boxConfig.latestUpdate ?? {};
const upData = reactive(
  ["ycbox", "yctv"]
    .filter((key) => latestUpdate[key])
    .map((key) => {
      const sec = latestUpdate[key];
      return {
        key,
        title: `${sec.name} ${sec.version ? sec.version : ""} · ${sec.date}${sec.platform ? "（" + sec.platform + "）" : ""}`,
        list: sec.items ?? [],
      };
    }),
);

// 跳转源代码仓库
const jumpTo = (url) => {
  window.open(url);
};
</script>

<style lang="scss" scoped>
.set {
  position: absolute;
  top: 50%;
  left: 50%;
  -webkit-transform: translate(-50%, -50%);
  transform: translate(-50%, -50%);
  width: 80%;
  height: 80%;
  background: rgb(255 255 255 / 40%);
  border-radius: 6px;
  padding: 40px;

  .close {
    position: absolute;
    top: 14px;
    right: 14px;
    width: 28px;
    height: 28px;

    &:hover {
      transform: scale(1.2);
    }

    &:active {
      transform: scale(1);
    }
  }

  .el-row {
    height: 100%;
    flex-wrap: nowrap;

    .left {
      height: 100%;
      padding-left: 40px !important;
      padding-bottom: 20px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;

      .logo {
        transform: translateY(-8%);
        padding-left: 22px;
        width: 100%;
        height: 260px;
        min-height: 140px;
        .bg {
          font-size: 3rem;
          font-weight: bold;
        }

        .sm {
          margin-left: 6px;
          font-size: 1.2rem;
          opacity: 0.8;
        }

        @media (max-width: 990px) {
          .bg {
            font-size: 2.6rem;
          }
          .sm {
            font-size: 1.1rem;
          }
        }
        @media (max-width: 825px) {
          .bg {
            font-size: 2.2rem;
          }
          .sm {
            font-size: 1rem;
          }
        }
      }

      .version {
        display: flex;
        flex-direction: row;
        align-items: center;

        .num {
          font-size: 2rem;
          font-family: "Pacifico-Regular";
        }

        .github {
          width: 24px;
          height: 24px;
          margin-left: 12px;
          margin-top: 6px;

          &:hover {
            transform: scale(1.2);
          }
        }
      }

      .update {
        margin-top: 30px;
        height: 100%;

        :deep(.el-card__body) {
          height: 100%;

          .upnote {
            padding: 20px;
            height: calc(100% - 56px);
            overflow-y: auto;

            .update {
              padding-bottom: 16px;
              font-weight: bold;
              opacity: 0.8;
            }

            .uptext {
              display: flex;
              flex-direction: row;
              align-items: center;
              padding-bottom: 16px;

              &:nth-last-of-type(1) {
                padding: 0;
              }

              .i-icon {
                width: 22px;
                height: 22px;
                margin-right: 8px;
              }
            }
          }

          .up-section + .up-section {
            margin-top: 16px;
            padding-top: 16px;
            border-top: 1px dashed rgb(0 0 0 / 15%);
          }
        }
      }
    }

    .right {
      height: 100%;
      padding-right: 40px !important;
      display: flex;
      flex-direction: column;
      justify-content: center;

      .title {
        display: flex;
        align-items: center;
        flex-direction: row;
        font-size: 18px;
        margin-bottom: 16px;

        .i-icon {
          width: 28px;
          height: 28px;
          margin-right: 6px;
        }
      }
    }
  }
}
</style>

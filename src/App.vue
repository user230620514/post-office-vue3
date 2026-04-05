<template>
<div id="app" :class="{ 'is-home': isHome }">
    <div class="site-shell">
        <header class="site-header">
            <div class="header-inner">
                <router-link class="brand" to="/">
                    <span class="brand-badge">TIME POST</span>
                    <div class="brand-copy">
                        <strong>拾光邮局</strong>
                        <span>Deliver words to the right future.</span>
                    </div>
                </router-link>

                <el-menu router :default-active="activeIndex" class="site-menu" mode="horizontal" @select="handleSelect" background-color="transparent" text-color="#c6d0e3" active-text-color="#f6d58a">
                    <el-menu-item class="menu-item" index="/">首页</el-menu-item>
                    <el-menu-item class="menu-item" index="/write">写一封信</el-menu-item>
                    <el-menu-item class="menu-item" index="/public">公开信</el-menu-item>
                    <el-menu-item class="menu-item" index="/letters">信件列表</el-menu-item>
                    <el-menu-item class="menu-item" index="/extract">手动提取</el-menu-item>
                    <el-menu-item class="menu-item" index="/faq">常见问题</el-menu-item>
                </el-menu>
            </div>
        </header>

        <transition name="page-slide" mode="out-in">
            <router-view />
        </transition>

        <footer class="site-footer">
            <div class="footer-inner">
                <div class="footer-brand">
                    <strong>拾光邮局</strong>
                    <span>为郑重表达保留一份时间感。</span>
                </div>
                <div class="footer-meta">
                    <span>© 2023</span>
                    <span>粤ICP备2024334870号</span>
                    <span>本站已运行：{{ runtimeText }}</span>
                </div>
                <div class="footer-stats">
                    <div class="footer-stat">
                        <span>已投递信件</span>
                        <strong>{{ stats.sentCount }}</strong>
                    </div>
                    <div class="footer-divider"></div>
                    <div class="footer-stat">
                        <span>待投递信件</span>
                        <strong>{{ stats.pendingCount }}</strong>
                    </div>
                </div>
            </div>
        </footer>
    </div>
</div>
</template>

<script>
import {
    Menu,
    MenuItem
} from 'element-ui';
import { getStats } from '@/api/index.js';
export default {
    components: {
        [Menu.name]: Menu,
        [MenuItem.name]: MenuItem
    },
    data() {
        return {
            activeIndex: '/',
            runtimeStart: '2023-01-01 00:00:00',
            runtimeText: '',
            runtimeTimer: null,
            stats: {
                sentCount: 0,
                pendingCount: 0
            }
        }
    },
    mounted() {
        this.activeIndex = this.$route.path;
        this.refreshRuntime();
        this.runtimeTimer = setInterval(this.refreshRuntime, 1000);
        this.loadFooterStats();
    },
    beforeDestroy() {
        if (this.runtimeTimer) {
            clearInterval(this.runtimeTimer);
        }
    },
    watch: {
        $route(to) {
            this.activeIndex = to.path;
        }
    },
    computed: {
        isHome() {
            return this.$route.path === '/';
        }
    },
    methods: {
        loadFooterStats() {
            getStats()
                .then(res => {
                    if (res.statusCode) {
                        this.stats.sentCount = res.data?.sentCount ?? 0;
                        this.stats.pendingCount = res.data?.pendingCount ?? 0;
                    } else {
                        this.$message.error(res.message);
                    }
                })
                .catch(() => {
                    this.$message.error('获取统计数据失败, 请稍后重试!');
                });
        },
        refreshRuntime() {
            const start = new Date(this.runtimeStart.replace(/-/g, '/')).getTime();
            const now = Date.now();
            let diff = Math.max(now - start, 0);
            const days = Math.floor(diff / (24 * 60 * 60 * 1000));
            diff %= 24 * 60 * 60 * 1000;
            const hours = Math.floor(diff / (60 * 60 * 1000));
            diff %= 60 * 60 * 1000;
            const minutes = Math.floor(diff / (60 * 1000));
            diff %= 60 * 1000;
            const seconds = Math.floor(diff / 1000);
            this.runtimeText = `${days}天 ${hours}小时 ${minutes}分钟 ${seconds}秒`;
        },
        handleSelect() {}
    }
}
</script>

<style lang="scss" scoped>
@import "./styles/responsive.scss";

#app {
    min-height: 100%;
    background: #F6F0E6;
}

#app.is-home {
    background:
        radial-gradient(circle at top left, rgba(196, 156, 90, 0.22), transparent 28%),
        radial-gradient(circle at top right, rgba(73, 104, 165, 0.2), transparent 26%),
        linear-gradient(180deg, #08111f 0%, #0d1728 18%, #111c30 54%, #f7f2e8 54.2%, #F6F0E6 100%);
}

.site-shell {
    min-height: 100vh;
    color: #152033;
}

.site-header {
    position: sticky;
    top: 0;
    z-index: 1001;
    backdrop-filter: blur(16px);
    background: rgba(7, 15, 28, 0.82);
    border-bottom: 1px solid rgba(246, 213, 138, 0.12);
}

.header-inner {
    max-width: 1280px;
    margin: 0 auto;
    min-height: 74px;
    padding: 0 32px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 24px;
}

.brand {
    display: inline-flex;
    align-items: center;
    gap: 16px;
    color: #f7f1e5;
    text-decoration: none;
}

.brand:hover {
    text-decoration: none;
}

.brand-badge {
    border: 1px solid rgba(246, 213, 138, 0.34);
    color: #f6d58a;
    padding: 8px 10px;
    border-radius: 999px;
    font-size: 12px;
    letter-spacing: 1.8px;
    background: rgba(246, 213, 138, 0.08);
}

.brand-copy {
    display: flex;
    flex-direction: column;
    gap: 4px;
}

.brand-copy strong {
    font-family: Georgia, "Times New Roman", serif;
    font-size: 24px;
    letter-spacing: 3px;
    font-weight: 600;
}

.brand-copy span {
    color: rgba(198, 208, 227, 0.82);
    font-size: 12px;
    letter-spacing: 0.6px;
}

.site-menu {
    border: none;
    display: flex;
    align-items: center;
    min-height: 74px;
}

::v-deep .site-menu.el-menu--horizontal {
    border-bottom: none;
}

::v-deep .site-menu.el-menu--horizontal > .el-menu-item {
    height: 74px;
    line-height: 74px;
    border-bottom: 2px solid transparent;
    font-size: 14px;
    padding: 0 18px;
}

::v-deep .site-menu.el-menu--horizontal > .el-menu-item.is-active {
    border-bottom-color: #f6d58a;
    color: #f6d58a !important;
}

::v-deep .site-menu.el-menu--horizontal > .el-menu-item:hover,
::v-deep .site-menu.el-menu--horizontal > .el-menu-item:focus {
    background-color: transparent !important;
}

.hero-banner {
    position: relative;
    overflow: hidden;
    padding: 58px 0 76px;
}

.hero-overlay {
    position: absolute;
    inset: 0;
    background:
        linear-gradient(90deg, rgba(4, 10, 20, 0.9) 0%, rgba(8, 17, 31, 0.72) 40%, rgba(8, 17, 31, 0.24) 100%),
        linear-gradient(180deg, rgba(255, 255, 255, 0.02), rgba(255, 255, 255, 0));
}

.hero-inner {
    position: relative;
    z-index: 1;
    max-width: 1280px;
    margin: 0 auto;
    padding: 0 32px;
    display: grid;
    grid-template-columns: minmax(0, 1.45fr) minmax(300px, 0.8fr);
    gap: 34px;
    align-items: end;
}

.hero-copy {
    color: #f7f1e5;
}

.eyebrow {
    display: inline-flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 18px;
    color: #f6d58a;
    font-size: 12px;
    letter-spacing: 2.2px;
}

.eyebrow::before {
    content: '';
    width: 46px;
    height: 1px;
    background: rgba(246, 213, 138, 0.7);
}

.hero-copy h1 {
    margin: 0;
    white-space: pre-line;
    font-family: Georgia, "Times New Roman", "Microsoft YaHei", serif;
    font-size: 58px;
    line-height: 1.12;
    letter-spacing: 1.8px;
    max-width: 760px;
}

.hero-desc {
    margin-top: 22px;
    max-width: 720px;
    color: rgba(231, 236, 245, 0.84);
    font-size: 17px;
    line-height: 1.9;
}

.hero-actions {
    margin-top: 26px;
    display: flex;
    flex-wrap: wrap;
    gap: 14px;
}

.btn-primary,
.btn-ghost {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    padding: 12px 24px;
    border-radius: 999px;
    font-size: 14px;
    letter-spacing: 1.2px;
    text-decoration: none;
    transition: transform 0.2s ease, box-shadow 0.2s ease, background 0.2s ease, color 0.2s ease;
}

.btn-primary {
    background: #f6d58a;
    color: #1b2233;
    box-shadow: 0 16px 32px rgba(246, 213, 138, 0.25);
}

.btn-primary:hover {
    transform: translateY(-1px);
    box-shadow: 0 18px 36px rgba(246, 213, 138, 0.35);
}

.btn-ghost {
    border: 1px solid rgba(246, 213, 138, 0.45);
    color: #f7f1e5;
    background: rgba(255, 255, 255, 0.06);
}

.btn-ghost:hover {
    transform: translateY(-1px);
    background: rgba(255, 255, 255, 0.12);
}

.hero-meta {
    margin-top: 20px;
    display: flex;
    flex-wrap: wrap;
    gap: 12px;
}

.hero-meta span {
    border: 1px solid rgba(246, 213, 138, 0.18);
    background: rgba(255, 255, 255, 0.05);
    color: #f7f1e5;
    padding: 10px 16px;
    border-radius: 999px;
    font-size: 13px;
    letter-spacing: 1px;
}

.hero-panel {
    justify-self: end;
    width: min(360px, 100%);
    background: linear-gradient(180deg, rgba(15, 25, 43, 0.88), rgba(10, 18, 31, 0.94));
    border: 1px solid rgba(246, 213, 138, 0.16);
    box-shadow: 0 24px 80px rgba(0, 0, 0, 0.28);
    border-radius: 24px;
    padding: 26px 24px;
    color: #ecf1fa;
}

.panel-title {
    color: #f6d58a;
    font-size: 12px;
    letter-spacing: 2px;
    margin-bottom: 18px;
}

.hero-panel ul {
    display: flex;
    flex-direction: column;
    gap: 14px;
}

.hero-panel li {
    position: relative;
    padding-left: 18px;
    line-height: 1.8;
    color: rgba(236, 241, 250, 0.88);
}

.hero-panel li::before {
    content: '';
    position: absolute;
    left: 0;
    top: 12px;
    width: 7px;
    height: 7px;
    border-radius: 50%;
    background: #f6d58a;
    box-shadow: 0 0 0 4px rgba(246, 213, 138, 0.12);
}

.page-slide-enter-active,
.page-slide-leave-active {
    transition: opacity 0.4s ease, transform 0.55s cubic-bezier(0.22, 1, 0.36, 1);
}

.page-slide-enter {
    opacity: 0;
    transform: translateX(60px);
}

.page-slide-leave-to {
    opacity: 0;
    transform: translateX(-60px);
}

.site-main {
    position: relative;
    z-index: 1;
    max-width: 1280px;
    margin: -24px auto 0;
    padding: 0 32px 56px;
}

.page-slide-enter-active,
.page-slide-leave-active {
    transition: opacity 0.4s ease, transform 0.55s cubic-bezier(0.22, 1, 0.36, 1);
}

.page-slide-enter {
    opacity: 0;
    transform: translateX(60px);
}

.page-slide-leave-to {
    opacity: 0;
    transform: translateX(-60px);
}

.site-main {
    position: relative;
    z-index: 1;
    max-width: 1280px;
    margin: -24px auto 0;
    padding: 0 32px 56px;
}

.site-footer {
    border-top: 1px solid rgba(21, 32, 51, 0.08);
    background: rgba(250, 246, 238, 0.7);
}

.footer-inner {
    max-width: 1280px;
    margin: 0 auto;
    padding: 18px 32px 24px;
    display: grid;
    grid-template-columns: minmax(180px, 1fr) minmax(280px, 2fr) minmax(220px, 1fr);
    gap: 16px 28px;
    align-items: center;
    color: #54627c;
}

.footer-brand strong {
    display: block;
    color: #152033;
    margin-bottom: 4px;
    font-family: Georgia, "Times New Roman", serif;
    letter-spacing: 2px;
}

.footer-brand span {
    font-size: 13px;
    line-height: 1.7;
}

.footer-meta {
    display: flex;
    flex-wrap: wrap;
    gap: 12px 18px;
    font-size: 13px;
    line-height: 1.6;
}

.footer-meta span {
    display: inline-flex;
    align-items: center;
    gap: 8px;
}

.footer-meta span::before {
    content: '';
    width: 6px;
    height: 6px;
    border-radius: 50%;
    background: rgba(176, 139, 74, 0.5);
}

.footer-meta span:first-child::before {
    content: none;
}

.footer-stats {
    display: flex;
    align-items: center;
    justify-content: flex-end;
    gap: 18px;
    color: #1a2437;
}

.footer-stat {
    display: flex;
    flex-direction: column;
    gap: 4px;
    text-align: right;
}

.footer-stat span {
    font-size: 12px;
    letter-spacing: 1px;
    color: #6b7a93;
}

.footer-stat strong {
    font-size: 18px;
    color: #1a2437;
    letter-spacing: 1px;
}

.footer-divider {
    width: 1px;
    height: 32px;
    background: rgba(26, 36, 55, 0.12);
}

@media (max-width: 960px) {
    .header-inner,
    .hero-inner,
    .site-main,
    .footer-inner {
        padding-left: 18px;
        padding-right: 18px;
    }

    .footer-inner {
        grid-template-columns: 1fr;
        text-align: left;
    }

    .footer-stats {
        justify-content: flex-start;
    }

    .footer-stat {
        text-align: left;
    }

    .hero-inner {
        grid-template-columns: 1fr;
    }

    .hero-copy h1 {
        font-size: 40px;
    }

    .hero-panel {
        justify-self: stretch;
        width: 100%;
    }

    .footer-inner {
        flex-direction: column;
        align-items: flex-start;
    }
}
</style>

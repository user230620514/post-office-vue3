<template>
<div class="home-hero">
    <div class="hero-layer"></div>
    <div class="home-hero-inner">
        <div class="home-copy">
            <p class="home-eyebrow">TIME POST OFFICE</p>
            <h1>把每一次郑重，交给时间封存。</h1>
            <p class="home-desc">
                拾光邮局为每一份文字保留抵达的秩序。写给未来的自己、亲友或某个重要的时刻，
                让情感在对的时间被认真开启。
            </p>
            <div class="home-actions">
                <router-link class="btn-primary" to="/write">开始写信</router-link>
                <router-link class="btn-ghost" to="/public">浏览公开信</router-link>
            </div>
            <div class="home-highlights">
                <div class="highlight-card">
                    <strong>定时送达</strong>
                    <span>按时触达，保持庄重与仪式感。</span>
                </div>
                <div class="highlight-card">
                    <strong>公开存档</strong>
                    <span>精选文字进入公开档案，沉淀温度。</span>
                </div>
                <div class="highlight-card">
                    <strong>安全保密</strong>
                    <span>仅在指定时间送达，隐私不外泄。</span>
                </div>
            </div>
        </div>
        <div class="home-glass">
            <div class="glass-header">
                <span>今日邮局</span>
                <strong>Time Post Office</strong>
            </div>
            <div class="glass-body">
                <div class="glass-row">
                    <span>今日新信</span>
                    <strong>+{{ stats.todayCount }}</strong>
                </div>
                <div class="glass-row">
                    <span>预约发送</span>
                    <strong>{{ stats.pendingCount }}</strong>
                </div>
                <div class="glass-row">
                    <span>公开档案</span>
                    <strong>{{ stats.publicCount }}</strong>
                </div>
            </div>
            <p class="glass-note">实时统计</p>
        </div>
    </div>

    <section class="home-table">
        <div class="table-header">
            <div>
                <p class="table-eyebrow">PUBLIC ARCHIVE</p>
                <h2>公开信速览</h2>
                <p class="table-desc">展示最新的公开信件摘要，点击菜单可查看完整内容。</p>
            </div>
            <router-link class="btn-ghost" to="/public">查看全部公开信</router-link>
        </div>
        <div class="table-shell">
            <el-table :data="tableRows" class="table-box" stripe>
                <el-table-column prop="name" label="投递人" width="140"></el-table-column>
                <el-table-column prop="receiptEmail" label="邮箱" width="220"></el-table-column>
                <el-table-column prop="createTime" label="创建时间" width="180"></el-table-column>
                <el-table-column prop="sendTime" label="寄达时间" width="180"></el-table-column>
                <el-table-column prop="auditText" label="审核状态" width="140"></el-table-column>
                <el-table-column prop="preview" label="内容摘要"></el-table-column>
                <el-table-column label="操作" width="120" fixed="right">
                    <template slot-scope="scope">
                        <el-button v-if="scope.row.canView" type="text" class="table-link" @click="goDetail(scope.row)">查看</el-button>
                    </template>
                </el-table-column>
            </el-table>
        </div>
        <div class="mobile-cards">
            <div class="mobile-card" v-for="row in tableRows" :key="row.id || row.createTime || row.receiptEmail">
                <div class="mobile-card__header">
                    <div>
                        <p class="mobile-card__label">投递人</p>
                        <p class="mobile-card__value">{{ row.name || '-' }}</p>
                    </div>
                    <el-button v-if="row.canView" type="text" class="table-link" @click="goDetail(row)">查看</el-button>
                </div>
                <div class="mobile-card__row">
                    <span class="mobile-card__label">审核状态</span>
                    <span class="mobile-card__value">{{ row.auditText || '-' }}</span>
                </div>
                <div class="mobile-card__row">
                    <span class="mobile-card__label">邮箱</span>
                    <span class="mobile-card__value">{{ row.receiptEmail || '-' }}</span>
                </div>
                <div class="mobile-card__row">
                    <span class="mobile-card__label">创建时间</span>
                    <span class="mobile-card__value">{{ row.createTime || '-' }}</span>
                </div>
                <div class="mobile-card__row">
                    <span class="mobile-card__label">寄达时间</span>
                    <span class="mobile-card__value">{{ row.sendTime || '-' }}</span>
                </div>
                <div class="mobile-card__row mobile-card__row--stack">
                    <span class="mobile-card__label">内容摘要</span>
                    <span class="mobile-card__value">{{ row.preview || '-' }}</span>
                </div>
            </div>
        </div>
    </section>
</div>
</template>

<script>
import { Table, TableColumn } from 'element-ui';
import { getPublicLetter, getStats } from '@/api/index.js';
import dayjs from 'dayjs';

export default {
    components: {
        [Table.name]: Table,
        [TableColumn.name]: TableColumn
    },
    data() {
        return {
            stats: {
                todayCount: 0,
                pendingCount: 0,
                publicCount: 0
            },
            tableRows: []
        };
    },
    mounted() {
        this.loadStats();
        this.loadPublicPreview();
    },
    methods: {
        loadStats() {
            getStats()
                .then(res => {
                    if (res.statusCode) {
                        this.stats = res.data || this.stats;
                    } else {
                        this.$message.error(res.message);
                    }
                })
                .catch(() => {
                    this.$message.error('获取统计数据失败, 请稍后重试!');
                });
        },
        loadPublicPreview() {
            const params = {
                page: 1,
                pageSize: 6
            };
            const auditMap = {
                passed: '审核通过',
                reject: '审核驳回',
                checking: '待审核'
            };
            getPublicLetter(params)
                .then(res => {
                    if (res.statusCode) {
                        const list = res.data || [];
                        this.tableRows = list.map(item => {
                            const plainContent = item.content
                                ? item.content.replace(/<[^>]+>/g, '').replace(/\s+/g, ' ').trim()
                                : '';
                            const canView = item.publicAuditStatus === 'passed';
                            return {
                                ...item,
                                createTime: item.createTime ? dayjs(item.createTime).format('YYYY-MM-DD HH:mm') : '-',
                                sendTime: item.sendTime ? dayjs(item.sendTime).format('YYYY-MM-DD HH:mm') : '-',
                                auditText: auditMap[item.publicAuditStatus] || '-',
                                preview: canView && plainContent ? `${plainContent.slice(0, 36)}${plainContent.length > 36 ? '…' : ''}` : '-',
                                canView
                            };
                        });
                    } else {
                        this.$message.error(res.message);
                    }
                })
                .catch(() => {
                    this.$message.error('获取公开信列表失败, 请稍后重试!');
                });
        },
        goDetail(row) {
            this.$storage.write('public-detail', row);
            this.$router.push('/public/detail');
        }
    }
};
</script>

<style lang="scss" scoped>
.home-hero {
    position: relative;
    padding: 58px 0 80px;
    background:
        radial-gradient(circle at 15% 10%, rgba(250, 228, 184, 0.32), transparent 42%),
        radial-gradient(circle at 85% 0%, rgba(120, 160, 230, 0.22), transparent 44%),
        linear-gradient(180deg, rgba(9, 17, 30, 0.92), rgba(13, 22, 38, 0.88) 55%, rgba(245, 240, 228, 0.94) 55.2%, #F6F0E6 100%);
}

.hero-layer {
    display: none;
}

.home-hero-inner {
    position: relative;
    z-index: 1;
    max-width: 1280px;
    margin: 0 auto;
    padding: 0 32px 40px;
    display: grid;
    grid-template-columns: minmax(0, 1.3fr) minmax(260px, 0.7fr);
    gap: 32px;
    align-items: center;
}

.home-copy {
    color: #f7f1e5;
    animation: fadeRise 0.8s ease;
}

.home-eyebrow {
    font-size: 12px;
    letter-spacing: 3px;
    color: #f6d58a;
    margin-bottom: 18px;
}

.home-copy h1 {
    margin: 0 0 18px;
    font-size: 54px;
    line-height: 1.12;
    letter-spacing: 1.6px;
    font-family: "Libre Baskerville", Georgia, "Times New Roman", serif;
}

.home-desc {
    margin: 0;
    max-width: 620px;
    font-size: 17px;
    line-height: 1.9;
    color: rgba(233, 238, 247, 0.86);
}

.home-actions {
    margin-top: 26px;
    display: flex;
    flex-wrap: wrap;
    gap: 14px;
}

.home-highlights {
    margin-top: 32px;
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
    gap: 16px;
}

.highlight-card {
    border-radius: 18px;
    padding: 16px 18px;
    background: rgba(255, 255, 255, 0.08);
    border: 1px solid rgba(255, 255, 255, 0.14);
    color: #f9f3e8;
    box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.1);
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.highlight-card:hover {
    transform: translateY(-6px);
    box-shadow: 0 18px 36px rgba(0, 0, 0, 0.28);
}

.highlight-card strong {
    display: block;
    margin-bottom: 6px;
    font-size: 15px;
    letter-spacing: 1px;
}

.highlight-card span {
    font-size: 13px;
    color: rgba(233, 238, 247, 0.78);
    line-height: 1.6;
}

.home-glass {
    position: relative;
    z-index: 1;
    padding: 24px;
    border-radius: 26px;
    background: linear-gradient(140deg, rgba(255, 255, 255, 0.14), rgba(255, 255, 255, 0.04));
    border: 1px solid rgba(255, 255, 255, 0.18);
    color: #f4eee2;
    box-shadow: 0 28px 68px rgba(6, 12, 22, 0.45);
    backdrop-filter: blur(10px);
    animation: floatUp 1.2s ease;
}

.glass-header {
    display: flex;
    flex-direction: column;
    gap: 6px;
    margin-bottom: 18px;
}

.glass-header span {
    font-size: 12px;
    letter-spacing: 2px;
    color: rgba(246, 213, 138, 0.9);
}

.glass-header strong {
    font-size: 20px;
    letter-spacing: 1px;
}

.glass-body {
    display: grid;
    gap: 12px;
}

.glass-row {
    display: flex;
    justify-content: space-between;
    padding: 10px 12px;
    border-radius: 12px;
    background: rgba(8, 15, 26, 0.5);
    border: 1px solid rgba(255, 255, 255, 0.08);
}

.glass-row span {
    font-size: 13px;
    color: rgba(236, 242, 252, 0.8);
}

.glass-row strong {
    color: #f6d58a;
    letter-spacing: 1px;
}

.glass-note {
    margin-top: 18px;
    font-size: 12px;
    color: rgba(234, 239, 247, 0.6);
}

.home-table {
    position: relative;
    z-index: 1;
    max-width: 1280px;
    margin: 0 auto;
    padding: 26px 32px 0;
    display: flex;
    flex-direction: column;
    gap: 20px;
}

.table-shell {
    background: transparent;
}

.table-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 24px;
}

.table-eyebrow {
    font-size: 12px;
    letter-spacing: 2px;
    color: #b08b4a;
    margin-bottom: 8px;
}

.table-header h2 {
    margin: 0 0 6px;
    font-size: 28px;
    color: #1a2437;
    font-family: "Libre Baskerville", Georgia, "Times New Roman", serif;
    letter-spacing: 1.6px;
}

.table-desc {
    margin: 0;
    color: #5c6b85;
    font-size: 14px;
    line-height: 1.8;
}

.table-box {
    width: 100%;
    border-radius: 12px;
    overflow: hidden;
    background: transparent;
    box-shadow: none;
}

.table-link {
    color: #b08b4a;
    font-weight: 600;
    padding: 0;
}

::v-deep .el-table {
    background: transparent;
}

::v-deep .el-table th {
    background: #efe6d7;
    color: #1a2437;
    font-weight: 600;
}

::v-deep .el-table tr {
    background: transparent;
}

::v-deep .el-table__body-wrapper {
    background: transparent;
}

::v-deep .el-table td,
::v-deep .el-table th.is-leaf {
    border-bottom: 1px solid rgba(26, 36, 55, 0.08);
}

::v-deep .el-table__fixed-right {
    box-shadow: none;
}

::v-deep .el-table__fixed-right::before,
::v-deep .el-table__fixed::before {
    background-color: transparent;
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
    color: #1a2437;
    background: rgba(255, 255, 255, 0.65);
}

.btn-ghost:hover {
    transform: translateY(-1px);
    background: rgba(255, 255, 255, 0.9);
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
    color: #1a2437;
    background: rgba(255, 255, 255, 0.65);
}

.btn-ghost:hover {
    transform: translateY(-1px);
    background: rgba(255, 255, 255, 0.9);
}

@keyframes fadeRise {
    from {
        opacity: 0;
        transform: translateY(16px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

@keyframes floatUp {
    0% {
        opacity: 0;
        transform: translateY(26px);
    }
    100% {
        opacity: 1;
        transform: translateY(0);
    }
}

@media (max-width: 960px) {
    .home-hero-inner {
        grid-template-columns: 1fr;
    }

    .home-copy h1 {
        font-size: 38px;
    }

    .table-header {
        flex-direction: column;
        align-items: flex-start;
    }

    .home-glass {
        margin-bottom: 24px;
    }
}
@media (max-width: 768px) {
    .table-shell {
        display: none;
    }

    .mobile-cards {
        display: grid !important;
    }

    .home-table .table-header {
        flex-direction: column;
        align-items: flex-start;
        gap: 12px;
    }
}

.mobile-cards {
    display: none;
    gap: 14px;
}

.mobile-card {
    background: rgba(255, 255, 255, 0.92);
    border: 1px solid rgba(26, 36, 55, 0.12);
    border-radius: 14px;
    padding: 14px 16px;
    box-shadow: 0 12px 24px rgba(26, 36, 55, 0.08);
}

.mobile-card__header {
    display: flex;
    align-items: flex-start;
    justify-content: space-between;
    gap: 12px;
}

.mobile-card__row {
    display: grid;
    grid-template-columns: 80px 1fr;
    gap: 12px;
    margin-top: 10px;
}

.mobile-card__row--stack {
    grid-template-columns: 1fr;
}

.mobile-card__label {
    font-size: 12px;
    letter-spacing: 1px;
    text-transform: uppercase;
    color: #b08b4a;
}

.mobile-card__value {
    color: #1a2437;
    font-size: 14px;
    line-height: 1.6;
    word-break: break-all;
}

</style>

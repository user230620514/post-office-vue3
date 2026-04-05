<template>
<div class="public-box">
    <div class="table-header">
        <div>
            <p class="table-eyebrow">PUBLIC ARCHIVE</p>
            <h2>公开信列表</h2>
            <p class="table-desc">公开信以表格形式展示，点击查看进入详情页。</p>
        </div>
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
    <div class="pagination" v-if="!isExtract">
        <el-pagination @current-change="pageChange" background layout="prev, pager, next" :total="pageControl.total"></el-pagination>
    </div>
</div>
</template>

<script>
import {
    Pagination,
    Table,
    TableColumn,
    Button
} from 'element-ui';
import {
    getPublicLetter
} from '@/api/index.js';
import dayjs from 'dayjs';
export default {
    components: {
        [Pagination.name]: Pagination,
        [Table.name]: Table,
        [TableColumn.name]: TableColumn,
        [Button.name]: Button
    },
    data() {
        return {
            pageControl: {
                page: 1,
                pageSize: 6,
                list: [],
                total: 0
            },
            tableRows: [],
            isExtract: false
        };
    },

    beforeMount() {},

    mounted() {
        let _data = this.$storage.read('extract-data');
        if (_data) {
            this.isExtract = true;
            this.pageControl.list = [_data];
            this.pageControl.total = 1;
            this.tableRows = this.buildRows(this.pageControl.list);
            this.$storage.remove('extract-data');
        } else {
            this.loadData();
        }
    },

    methods: {
        loadData() {
            let params = {
                page: this.pageControl.page,
                pageSize: this.pageControl.pageSize
            };
            const loading = this.$loading({
                lock: true,
                text: 'Loading',
                spinner: 'el-icon-loading',
                background: 'rgba(0, 0, 0, 0.7)'
            });
            getPublicLetter(params)
                .then(res => {
                    loading.close();
                    if (res.statusCode) {
                        this.pageControl.list = res.data;
                        this.pageControl.total = res.totalCount;
                        this.tableRows = this.buildRows(this.pageControl.list || []);
                    } else {
                        this.$message.error(res.message);
                    }
                })
                .catch(err => {
                    loading.close();
                    this.$message.error(err || '获取公开信列表失败, 请稍后重试!');
                });
        },
        buildRows(list) {
            const auditMap = {
                passed: '审核通过',
                reject: '审核驳回',
                checking: '待审核'
            };
            return list.map(item => {
                const plainContent = item.content
                    ? item.content.replace(/<[^>]+>/g, '').replace(/\s+/g, ' ').trim()
                    : '';
                const canView = item.publicAuditStatus === 'passed';
                return {
                    ...item,
                    receiptEmail: this.maskEmail(item.receiptEmail),
                    createTime: item.createTime ? dayjs(item.createTime).format('YYYY-MM-DD HH:mm') : '-',
                    sendTime: item.sendTime ? dayjs(item.sendTime).format('YYYY-MM-DD HH:mm') : '-',
                    auditText: auditMap[item.publicAuditStatus] || '-',
                    preview: canView && plainContent ? `${plainContent.slice(0, 36)}${plainContent.length > 36 ? '…' : ''}` : '-',
                    canView
                };
            });
        },
        goDetail(row) {
            this.$storage.write('public-detail', row);
            this.$router.push('/public/detail');
        },
        maskEmail(email) {
            if (!email) return '';
            return email.replace(/(\d{3})(\d+)(\d{0})/, (x, y, z, p) => {
                let i = '';
                while (i.length < z.length) {
                    i += '*';
                }
                return y + i + p;
            });
        },
        pageChange(e) {
            this.pageControl.page = e;
            this.loadData();
        }
    }
};
</script>

<style lang="scss" scoped>
.public-box {
    min-height: 70vh;
    display: flex;
    flex-direction: column;
    gap: 18px;
    max-width: 1280px;
    margin: 0 auto;
    padding: 32px;
    background: #F6F0E6;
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

.table-shell {
    background: transparent;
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

.pagination {
    width: 100%;
    text-align: right;
    margin-top: 6px;
}
@media (max-width: 768px) {
    .table-shell {
        display: none;
    }

    .mobile-cards {
        display: grid !important;
    }

    .pagination {
        text-align: center;
    }

    .public-box {
        padding: 24px 16px 32px;
    }
}

.mobile-cards {
    display: none;
    gap: 14px;
}

.mobile-card {
    background: #fdf8ef;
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

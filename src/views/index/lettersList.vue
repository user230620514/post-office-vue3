<template>
	<div class="letters-box">
		<div class="table-header">
			<div>
				<p class="table-eyebrow">LETTER ARCHIVE</p>
				<h2>信件列表</h2>
				<p class="table-desc">已寄送与待寄送的信件记录一览。</p>
			</div>
		</div>
		<div class="table-shell">
			<el-table :data="pageControl.list" class="table-box" stripe>
				<el-table-column style="width: 100%" align="center" prop="name" label="昵称" width="120"></el-table-column>
				<el-table-column align="center" prop="receiptEmail" label="email地址" width="220"></el-table-column>
				<el-table-column align="center" prop="createTime" label="创建时间" width="220"></el-table-column>
				<el-table-column align="center" prop="sendTime" label="收信时间" width="220"></el-table-column>
				<el-table-column align="center" prop="auditText" label="审核状态" width="140"></el-table-column>
				<el-table-column align="center" prop="statusText" label="当前状态  "></el-table-column>
			</el-table>
		</div>
		<div class="mobile-cards">
			<div class="mobile-card" v-for="row in pageControl.list" :key="row.id || row.createTime || row.receiptEmail">
				<div class="mobile-card__header">
					<div>
						<p class="mobile-card__label">昵称</p>
						<p class="mobile-card__value">{{ row.name || '-' }}</p>
					</div>
					<span class="mobile-chip">{{ row.statusText || '-' }}</span>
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
					<span class="mobile-card__label">收信时间</span>
					<span class="mobile-card__value">{{ row.sendTime || '-' }}</span>
				</div>
			</div>
		</div>
		<div class="pagination"><el-pagination @current-change="pageChange" background layout="prev, pager, next" :total="pageControl.total"></el-pagination></div>
	</div>
</template>

<script>
import { Table, TableColumn, Pagination } from 'element-ui';
import { getAllLetter } from '@/api/index.js';
import dayjs from 'dayjs';
export default {
	components: {
		[Table.name]: Table,
		[TableColumn.name]: TableColumn,
		[Pagination.name]: Pagination
	},
	data() {
		return {
			pageControl: {
				page: 1,
				pageSize: 10,
				list: [],
				total: 0
			},
			statusTexts: ['尚未寄送', '已寄送']
		};
	},

	beforeMount() {},

	mounted() {
		this.loadData();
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
			getAllLetter(params)
				.then(res => {
					loading.close();
					if (res.statusCode) {
						this.pageControl.list = res.data;
						this.setField();
						this.pageControl.total = res.totalCount;
					} else {
						this.$message.error(res.message);
					}
				})
				.catch(err => {
					loading.close();
					this.$message.error(err || '获取邮件列表失败, 请稍后重试!');
				});
		},
		pageChange(e) {
			console.log(e);
			this.pageControl.page = e;
			this.loadData();
		},
		setField() {
			let data = this.pageControl.list;
			const auditMap = {
				passed: '审核通过',
				reject: '审核驳回',
				checking: '待审核'
			};
			try {
				data.forEach(item => {
					item.createTime = dayjs(item.createTime).format('YYYY-MM-DD HH:mm');
					item.sendTime = dayjs(item.sendTime).format('YYYY-MM-DD HH:mm');
					item.statusText = this.statusTexts[item.status - 1];
					item.auditText = auditMap[item.publicAuditStatus] || '-';
				});
			} catch (e) {
				console.log(e);
			}
		}
	}
};
</script>

<style lang="scss" scoped>
.letters-box {
	min-height: 70vh;
	display: flex;
	flex-direction: column;
	gap: 18px;
	max-width: 1280px;
	margin: 30px auto 0;
	padding: 32px;
	background: #F6F0E6;

	.table-box {
		width: 100%;
		border-radius: 12px;
		overflow: hidden;
		background: transparent;
		box-shadow: none;
	}

	.pagination {
		width: 100%;
		text-align: right;
		margin-top: 6px;
	}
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

	.letters-box {
		margin: 16px;
		padding: 16px;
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

.mobile-chip {
	padding: 4px 10px;
	border-radius: 999px;
	background: rgba(176, 139, 74, 0.16);
	color: #8b6a34;
	font-size: 12px;
	font-weight: 600;
	white-space: nowrap;
}

</style>

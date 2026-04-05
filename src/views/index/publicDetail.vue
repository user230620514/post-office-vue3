<template>
<div class="detail-shell">
    <div class="detail-header">
        <div>
            <p class="detail-eyebrow">PUBLIC LETTER</p>
            <h2>公开信详情</h2>
        </div>
        <router-link class="btn-ghost" to="/public">返回公开信</router-link>
    </div>

    <div v-if="letter" class="detail-card">
        <div class="detail-meta">
            <span>投递人：{{ letter.name }}</span>
            <span>邮箱：{{ letter.receiptEmail | hiddenEmail }}</span>
        </div>
        <div class="detail-meta">
            <span>创建时间：{{ letter.createTime | formatDate }}</span>
            <span>寄达时间：{{ letter.sendTime | formatDate }}</span>
        </div>
        <div class="detail-content" v-html="letter.content"></div>
    </div>
    <div v-else class="detail-empty">未找到公开信内容</div>
</div>
</template>

<script>
export default {
    data() {
        return {
            letter: null
        };
    },
    mounted() {
        this.letter = this.$storage.read('public-detail');
    }
};
</script>

<style lang="scss" scoped>
.detail-shell {
    max-width: 1280px;
    margin: 0 auto;
    padding: 32px;
    background: #F6F0E6;
    min-height: 70vh;
}

.detail-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 20px;
    margin-bottom: 24px;
}

.detail-eyebrow {
    font-size: 12px;
    letter-spacing: 2px;
    color: #b08b4a;
    margin-bottom: 6px;
}

.detail-header h2 {
    margin: 0;
    font-size: 28px;
    color: #1a2437;
    font-family: "Libre Baskerville", Georgia, "Times New Roman", serif;
    letter-spacing: 1.6px;
}

.detail-card {
    background: rgba(255, 255, 255, 0.82);
    border-radius: 18px;
    padding: 24px 28px;
    border: 1px solid rgba(26, 36, 55, 0.08);
}

.detail-meta {
    display: flex;
    flex-wrap: wrap;
    gap: 18px;
    color: #5c6b85;
    font-size: 14px;
    margin-bottom: 12px;
}

.detail-content {
    color: #1a2437;
    line-height: 1.9;
    font-size: 15px;
}

.detail-empty {
    padding: 32px;
    background: rgba(255, 255, 255, 0.8);
    border-radius: 18px;
    text-align: center;
    color: #6b778f;
}

.btn-ghost {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    padding: 10px 20px;
    border-radius: 999px;
    font-size: 13px;
    letter-spacing: 1px;
    text-decoration: none;
    border: 1px solid rgba(246, 213, 138, 0.45);
    color: #1a2437;
    background: rgba(255, 255, 255, 0.65);
    transition: transform 0.2s ease, box-shadow 0.2s ease, background 0.2s ease;
}

.btn-ghost:hover {
    transform: translateY(-1px);
    background: rgba(255, 255, 255, 0.9);
}
</style>

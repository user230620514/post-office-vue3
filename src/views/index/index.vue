<template>
<div class="index-box">
    <div class="form-shell">
        <div class="form-header">
            <p class="form-eyebrow">WRITE A LETTER</p>
            <h2>写给未来的信</h2>
            <p class="form-desc">填写收件人、投递时间与正文，让这封信在合适的那天到达。</p>
        </div>
        <el-form :model="ruleForm" :rules="rules" ref="ruleForm" label-width="190px" size="small" label-position="left" class="demo-ruleForm">
            <el-form-item class="media-mobile" label="您的昵称" prop="name">
                <el-input v-model="ruleForm.name" placeholder="请填写昵称, 将在邮件的标题中出现"></el-input>
            </el-form-item>
            <el-form-item class="media-mobile" label="收件邮箱" prop="email">
                <el-input v-model="ruleForm.email" placeholder="可以是你自己, 或是任何一个你想倾诉的人. 填写TA的邮箱地址, 形如 abc@163.com"></el-input>
            </el-form-item>
            <el-form-item class="media-mobile media-date-time" label="发信时间" required>
                <el-col :span="11">
                    <el-form-item class="not-media-mobile" prop="date1">
                        <el-date-picker :picker-options="pickerOptions1" type="date" placeholder="选择日期" v-model="ruleForm.date1" style="width: 100%;"></el-date-picker>
                    </el-form-item>
                </el-col>
                <el-col class="line" :span="2">-</el-col>
                <el-col :span="11">
                    <el-form-item class="not-media-mobile" prop="date2">
                        <el-time-picker placeholder="选择时间" v-model="ruleForm.date2" style="width: 100%;"></el-time-picker>
                    </el-form-item>
                </el-col>
            </el-form-item>
            <el-form-item class="media-mobile" label="是否公开" prop="type">
                <el-checkbox label="选中后, 信的内容将在&quot;公开信&quot;中展示, 所有人都可以浏览和评论" v-model="ruleForm.public"></el-checkbox>
            </el-form-item>
            <div class="edit_container">
                <quill-editor v-model="ruleForm.content" ref="myQuillEditor" :options="editorOption" @blur="onEditorBlur($event)" @focus="onEditorFocus($event)" @change="onEditorChange($event)"></quill-editor>
            </div>
            <el-form-item class="not-media-mobile">
                <div class="verification-box">
                    <img style="margin-right: 20px;" :src="imgSrc" @click="changeImg" />
                    <el-form-item prop="verificationCode">
                        <el-input style="width: 140px;margin-right: 20px;" v-model="ruleForm.verificationCode" placeholder="输入验证码"></el-input>
                    </el-form-item>
                    <el-button style="width: 120px;" type="primary" @click="submitForm('ruleForm')">提交</el-button>
                </div>
            </el-form-item>
        </el-form>
    </div>
    <el-upload name="photo" style="display: none;" :show-upload-list="false" :on-success="handleSuccess" :format="['jpg','jpeg','png','gif']" :action="`${this.url}/profile`">
        <el-button size="small" ref="photoUpload" type="primary">点击上传</el-button>
    </el-upload>
</div>
</template>

<script>
import axios from 'axios';
import {
    Form,
    FormItem,
    DatePicker,
    TimePicker,
    Col,
    Checkbox,
    Upload
} from 'element-ui';
import {
    Quill,
    quillEditor
} from 'vue-quill-editor';
import * as quillEmoji from 'quill-emoji';
import 'quill-emoji/dist/quill-emoji.css';
import {
    sendEmail
} from '@/api/index.js';
import dayjs from 'dayjs';
import {
    mixins
} from '@/utils/mixins';

Quill.register('modules/quillEmoji', quillEmoji);

export default {
    components: {
        [Form.name]: Form,
        [FormItem.name]: FormItem,
        [DatePicker.name]: DatePicker,
        [TimePicker.name]: TimePicker,
        [Col.name]: Col,
        [Checkbox.name]: Checkbox,
        [Upload.name]: Upload,
        quillEditor
    },
    mixins: [mixins],
    data() {
        return {
            pickerOptions1: {
                disabledDate(time) {
                    return time.getTime() < (Date.now() - 60 * 60 * 24 * 1000);
                }
            },
            ruleForm: {
                name: '',
                email: '',
                date1: '',
                date2: '',
                public: false,
                content: '',
                verificationCode: ''
            },
            rules: {
                name: [{ required: true, message: '请输入您的昵称', trigger: 'blur' }],
                email: [{ required: true, message: '请输入收件邮箱', trigger: 'blur' }, { validator: this.validEmail, trigger: 'blur' }],
                date1: [{ type: 'date', required: true, message: '请选择日期', trigger: 'change' }],
                date2: [{
                    type: 'date',
                    required: true,
                    message: '请选择时间',
                    trigger: 'change'
                }, {
                    validator: (rule, time, callback) => {
                        if (new Date(time).getTime() < new Date().getTime()) {
                            callback(new Error('必须大于当前时间'));
                        }
                        callback();
                    },
                    trigger: 'submit'
                }],
                type: [{ required: false }],
                verificationCode: [{ required: true, message: '请输入验证码', trigger: 'blur' }]
            },
            editorOption: {
                modules: {
                    'emoji-toolbar': true,
                    'emoji-shortname': true,
                    toolbar: {
                        container: [
                            ['bold', 'italic', 'underline', 'strike'],
                            ['blockquote', 'code-block'],
                            [{ header: 1 }, { header: 2 }],
                            [{ list: 'ordered' }, { list: 'bullet' }],
                            [{ script: 'sub' }, { script: 'super' }],
                            [{ indent: '-1' }, { indent: '+1' }],
                            [{ direction: 'rtl' }],
                            [{ size: ['small', false, 'large', 'huge'] }],
                            [{ header: [1, 2, 3, 4, 5, 6, false] }],
                            [{ font: [] }],
                            [{ color: [] }, { background: [] }],
                            [{ align: [] }],
                            ['clean'],
                            ['link', 'image', 'video', 'emoji']
                        ],
                        handlers: {
                            image(value) {
                                if (value) {
                                    document.querySelector('.el-upload .el-button').click();
                                } else {
                                    this.quill.format('image', false);
                                }
                            }
                        }
                    }
                }
            },
            captchaRequestToken: null,
            captchaObjectUrl: '',
            imgSrc: ''
        };
    },
    computed: {
        editor() {
            return this.$refs.myQuillEditor.quill;
        },
        url() {
            return process.env.VUE_APP_BASE_API;
        }
    },
    mounted() {
        this.refreshCaptcha();
    },
    beforeDestroy() {
        this.clearCaptchaObjectUrl();
    },
    methods: {
        handleSelect() {},
        clearCaptchaObjectUrl() {
            if (this.captchaObjectUrl) {
                URL.revokeObjectURL(this.captchaObjectUrl);
                this.captchaObjectUrl = '';
            }
        },
        async refreshCaptcha() {
            const captchaUrl = `${this.url}/captcha`;
            const token = `${Date.now()}-${Math.random()}`;
            this.captchaRequestToken = token;
            const response = await axios.get(captchaUrl, {
                withCredentials: true,
                responseType: 'blob',
                params: { _: Date.now() }
            });
            if (this.captchaRequestToken === token) {
                this.clearCaptchaObjectUrl();
                this.captchaObjectUrl = URL.createObjectURL(response.data);
                this.imgSrc = this.captchaObjectUrl;
            }
        },
        submitForm(formName) {
            this.$refs[formName].validate(valid => {
                if (!valid) {
                    return false;
                }
                if (!this.ruleForm.content) {
                    this.$message('请输入邮件内容');
                    return;
                }
                const params = {
                    name: this.ruleForm.name,
                    receiptEmail: this.ruleForm.email,
                    sendTime: this.jointDate(),
                    isPublic: this.ruleForm.public,
                    content: this.ruleForm.content,
                    verificationCode: this.ruleForm.verificationCode
                };
                if (this.compareToNow(params.sendTime)) {
                    this.$message('亲, 请选择未来时间发送!');
                    return;
                }
                const loading = this.$loading({
                    lock: true,
                    text: 'Loading',
                    spinner: 'el-icon-loading',
                    background: 'rgba(0, 0, 0, 0.7)'
                });
                sendEmail(params)
                    .then(res => {
                        loading.close();
                        if (res.statusCode) {
                            this.$message({ showClose: true, message: '发送成功', type: 'success' });
                            setTimeout(() => {
                                this.$storage.write('email-data', res.data || {});
                                this.$router.push('extract');
                            }, 400);
                        } else {
                            this.$message.error(res.message);
                            if (res.message === '验证码过期, 请点击重新获取' || res.message === '验证码错误') {
                                this.refreshCaptcha();
                            }
                        }
                    })
                    .catch(() => {
                        loading.close();
                        this.$message.error('发送失败, 请稍后重试');
                    });
            });
        },
        resetForm(formName) {
            this.$refs[formName].resetFields();
        },
        onEditorReady() {},
        onEditorBlur() {},
        onEditorFocus() {},
        onEditorChange() {},
        changeImg() {
            this.refreshCaptcha();
        },
        jointDate() {
            const q = dayjs(this.ruleForm.date1).format('YYYY-MM-DD HH:mm:ss').split(' ')[0];
            const h = dayjs(this.ruleForm.date2).format('YYYY-MM-DD HH:mm:ss').split(' ')[1];
            return `${q} ${h}`;
        },
        compareToNow(date) {
            let result = false;
            if (date) {
                new Date().getTime() > new Date(date).getTime() ? result = true : '';
            }
            return result;
        },
        handleSuccess(res) {
            if (res.statusCode) {
                const quill = this.$refs.myQuillEditor.quill;
                const length = quill.getSelection().index;
                quill.insertEmbed(length, 'image', `${this.url || location.origin}/${res.data.filename}`);
                quill.setSelection(length + 1);
            } else {
                this.$message.error('图片插入失败');
            }
        }
    }
};
</script>

<style lang="scss" scoped>
.index-box {
    width: 100%;
    min-height: 70vh;
    height: auto;
    background: #F6F0E6;
    padding: 24px 0 40px;

    .form-shell {
        border-radius: 26px;
        padding: 28px 30px 26px;
        background: transparent;
        box-shadow: none;
        border: none;
        backdrop-filter: none;
    }

    .form-header {
        margin-bottom: 22px;
    }

    .form-eyebrow {
        font-size: 12px;
        letter-spacing: 2.2px;
        color: #b08b4a;
        margin-bottom: 8px;
    }

    .form-header h2 {
        margin: 0 0 6px;
        font-size: 28px;
        color: #1a2437;
        font-family: Georgia, "Times New Roman", "Microsoft YaHei", serif;
        letter-spacing: 2px;
    }

    .form-desc {
        margin: 0;
        color: #5c6b85;
        line-height: 1.8;
        font-size: 14px;
    }

    .demo-ruleForm {
        display: flex;
        flex: 1;
        flex-direction: column;
        text-align: left;
        padding: 18px 2% 0 2%;

        .edit_container {
            margin-bottom: 18px;
        }

        .verification-box {
            display: flex;
            justify-content: flex-end;
            align-items: center;
        }

        .line {
            text-align: center;
        }
    }
}

.el-form-item--small .el-form-item {
    margin-bottom: 0;
}

::v-deep .ql-editor {
    min-height: 240px;
}
</style>

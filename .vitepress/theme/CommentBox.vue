<template>
  <section v-if="frontmatter.layout !== 'page' && !frontmatter.isRedirect && !frontmatter.noComments" class="mc-comments-wrapper" aria-label="دیدگاه‌ها و پرسش و پاسخ">
    <div class="mc-comments-header">
      <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 10px;">
        <h2 style="margin: 0 !important; border: none !important; padding: 0 !important; font-size: 18px !important;">💬 دیدگاه‌ها و پرسش و پاسخ پلیرها ({{ toPersianDigits(comments.length) }})</h2>
        <span class="mc-tag mc-tag-green">⚡ ارسال دیدگاه</span>
      </div>
      <p style="margin-top: 8px !important;">سوال، تجربه، آی‌پی سرور یا ترفند جدیدی برای این بخش دارید؟ اینجا بنویسید تا سایر پلیرها استفاده کنند.</p>
    </div>

    <div class="mc-comment-form">
      <div class="mc-form-row">
        <input v-model="name" type="text" placeholder="نام یا آیدی ماینکرفت شما..." class="mc-input" aria-label="نام یا آیدی شما" />
        <select v-model="type" class="mc-input mc-select" aria-label="نوع دیدگاه">
          <option value="نظر یا سوال">💭 نظر یا سوال</option>
          <option value="تجربه و ترفند بازی">🔥 تجربه و ترفند بازی</option>
          <option value="پیشنهاد آپدیت مقاله">🔄 پیشنهاد آپدیت مقاله</option>
          <option value="معرفی ماد یا فایل">📦 معرفی ماد یا لینک فایل</option>
          <option value="ثبت سرور جدید">🌐 معرفی و ثبت سرور</option>
        </select>
      </div>
      <textarea v-model="text" rows="3" placeholder="متن نظر، سوال، مشخصات سرور یا ترفند خود را اینجا بنویسید..." class="mc-input mc-textarea" aria-label="متن دیدگاه"></textarea>
      <div style="display: flex; align-items: center; justify-content: space-between; gap: 12px; flex-wrap: wrap;">
        <button @click="addComment" type="button" class="mc-btn mc-btn-primary" style="border:none; cursor:pointer;">ارسال دیدگاه 🚀</button>
        <span v-if="submittedMsg" style="color: #1bd96a; font-size: 13.5px; font-weight: 700;">{{ submittedMsg }}</span>
      </div>
    </div>

    <div v-if="comments.length > 0" class="mc-comments-list">
      <div v-for="(c, idx) in comments" :key="c.id || idx" class="mc-comment-item">
        <div class="mc-comment-top">
          <div style="display: flex; align-items: center; gap: 8px; flex-wrap: wrap;">
            <b>👤 {{ c.name }}</b>
            <time
              :datetime="new Date(c.createdAt || Date.now()).toISOString()"
              style="font-size: 11.5px; color: #94a3b8;"
            >
              {{ formatRelativeTime(c.createdAt, nowTick) }}
            </time>
          </div>
          <div style="display: flex; align-items: center; gap: 8px;">
            <span class="mc-tag mc-tag-green">{{ c.type }}</span>
            <button
              @click="toggleLike(idx)"
              type="button"
              :style="{
                background: c.liked ? 'rgba(27, 217, 106, 0.2)' : 'var(--mc-btn-glass-bg)',
                border: c.liked ? '1px solid #1bd96a' : '1px solid var(--mc-border-strong)',
                color: c.liked ? 'var(--mc-accent)' : 'var(--mc-text-muted)',
                padding: '3px 10px',
                borderRadius: '8px',
                fontSize: '12px',
                cursor: 'pointer',
                fontFamily: 'inherit'
              }"
            >
              👍 {{ toPersianDigits(c.likes || 0) }}
            </button>
          </div>
        </div>
        <p>{{ c.text }}</p>
      </div>
    </div>

    <div v-else class="mc-empty-state" style="padding: 18px; font-size: 13.5px;">
      هنوز دیدگاهی برای این صفحه ثبت نشده است؛ اولین نفری باشید که سوال یا تجربه خود را ثبت می‌کند.
    </div>

    <div v-if="GISCUS_CONFIG.enabled" ref="giscusContainer" style="margin-top: 28px;"></div>
  </section>
</template>

<script setup>
import { ref, watch, onMounted, onUnmounted } from 'vue'
import { useRoute, useData } from 'vitepress'
import { formatRelativeTime, toPersianDigits } from './dateUtils.js'

const GISCUS_CONFIG = {
  enabled: false,
  repo: 'Deal-craft/mc-wiki',
  repoId: '',
  category: 'General',
  categoryId: ''
}

const route = useRoute()
const { frontmatter } = useData()
const name = ref('')
const type = ref('نظر یا سوال')
const text = ref('')
const submittedMsg = ref('')
const giscusContainer = ref(null)
const nowTick = ref(Date.now())
let tickTimer = null

const comments = ref([])

const getStorageKey = (path) => {
  const clean = path.replace(/\.html$/, '') || '/'
  return `playpedia_v5_comments_${clean}`
}

const saveToStorage = () => {
  if (typeof window === 'undefined') return
  try {
    const clean = route.path.replace(/\.html$/, '') || '/'
    localStorage.setItem(getStorageKey(clean), JSON.stringify(comments.value))
  } catch (e) {
    // ignore storage quota errors
  }
}

const loadComments = () => {
  if (typeof window === 'undefined') return
  nowTick.value = Date.now()
  const clean = route.path.replace(/\.html$/, '') || '/'
  try {
    const saved = localStorage.getItem(getStorageKey(clean))
    if (saved) {
      const parsed = JSON.parse(saved)
      if (Array.isArray(parsed)) {
        comments.value = parsed.map(c => ({
          ...c,
          createdAt: Number(c.createdAt) || Date.now()
        }))
        return
      }
    }
  } catch (e) {
    // ignore corrupted storage
  }
  comments.value = []
}

const toggleLike = (idx) => {
  const item = comments.value[idx]
  if (!item) return
  if (item.liked) {
    item.likes = Math.max(0, (item.likes || 1) - 1)
    item.liked = false
  } else {
    item.likes = (item.likes || 0) + 1
    item.liked = true
  }
  saveToStorage()
}

const addComment = () => {
  if (!name.value.trim() || !text.value.trim()) {
    submittedMsg.value = '⚠️ لطفاً نام و متن دیدگاه خود را وارد کنید.'
    setTimeout(() => { submittedMsg.value = '' }, 3000)
    return
  }
  const now = Date.now()
  nowTick.value = now
  comments.value.unshift({
    id: now.toString(),
    name: name.value.trim(),
    type: type.value,
    createdAt: now,
    likes: 1,
    liked: true,
    text: text.value.trim()
  })
  saveToStorage()
  name.value = ''
  text.value = ''
  submittedMsg.value = '✅ دیدگاه شما با موفقیت ثبت شد.'
  setTimeout(() => { submittedMsg.value = '' }, 3500)
}

onMounted(() => {
  loadComments()
  tickTimer = setInterval(() => {
    nowTick.value = Date.now()
  }, 30000)

  if (GISCUS_CONFIG.enabled && giscusContainer.value && GISCUS_CONFIG.repoId) {
    const script = document.createElement('script')
    script.src = 'https://giscus.app/client.js'
    script.setAttribute('data-repo', GISCUS_CONFIG.repo)
    script.setAttribute('data-repo-id', GISCUS_CONFIG.repoId)
    script.setAttribute('data-category', GISCUS_CONFIG.category)
    script.setAttribute('data-category-id', GISCUS_CONFIG.categoryId)
    script.setAttribute('data-mapping', 'pathname')
    script.setAttribute('data-strict', '0')
    script.setAttribute('data-reactions-enabled', '1')
    script.setAttribute('data-emit-metadata', '0')
    script.setAttribute('data-input-position', 'top')
    script.setAttribute('data-theme', 'dark_dimmed')
    script.setAttribute('data-lang', 'fa')
    script.crossOrigin = 'anonymous'
    script.async = true
    giscusContainer.value.appendChild(script)
  }
})

onUnmounted(() => {
  if (tickTimer) clearInterval(tickTimer)
})

watch(() => route.path, loadComments)
</script>

<style scoped>
.mc-comments-wrapper {
  margin-top: 32px;
  padding: 24px;
  background: var(--mc-bg-card);
  backdrop-filter: blur(14px);
  border: 1px solid var(--mc-border-strong);
  box-shadow: var(--mc-shadow);
  border-radius: 16px;
  direction: rtl;
  text-align: right;
}
.mc-comments-header {
  margin-bottom: 18px;
}
.mc-comments-header h2 {
  color: var(--mc-text-strong) !important;
  font-size: 18px !important;
  font-weight: 800 !important;
}
.mc-comments-header p {
  color: var(--mc-text-muted) !important;
  font-size: 13.5px;
}
.mc-comment-form {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-bottom: 24px;
}
.mc-form-row {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
}
.mc-input {
  background: var(--mc-bg-input);
  border: 1px solid var(--mc-border-strong);
  color: var(--mc-text-strong);
  padding: 10px 14px;
  border-radius: 10px;
  font-family: inherit;
  font-size: 14px;
  flex: 1;
}
.mc-input::placeholder {
  color: var(--mc-text-muted);
}
.mc-input:focus {
  outline: none;
  border-color: #1bd96a;
}
.mc-textarea {
  width: 100%;
  resize: vertical;
}
.mc-comments-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.mc-comment-item {
  background: var(--mc-bg-subtle);
  border: 1px solid var(--mc-border);
  padding: 14px 18px;
  border-radius: 14px;
}
.mc-comment-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8px;
  flex-wrap: wrap;
  gap: 8px;
}
.mc-comment-top b {
  color: var(--mc-accent);
  font-size: 14.5px;
}
.mc-comment-item p {
  margin: 0 !important;
  font-size: 14px;
  color: var(--mc-text-body);
  line-height: 1.8;
}
</style>

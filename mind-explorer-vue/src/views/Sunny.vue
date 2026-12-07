<template>
  <section>
    <header class="text-center mb-5">
      <h1 class="text-2xl md:text-3xl font-bold text-[#263746] m-0">☀️ 心灵晴天</h1>
      <p class="text-[#5A6B7C] mt-1 m-0">每天更新的善意与温暖——小木会在这里分享，也欢迎你留下你的名字，分享你的光。</p>
    </header>

    <!-- 加载态 -->
    <p v-if="loading" class="text-center text-[#5A6B7C] py-12 m-0">正在加载晴天的温暖… ☀️</p>

    <!-- 发布 -->
    <section v-else class="bg-white border border-[#E6EAF0] rounded-2xl p-4 mb-5">
      <textarea
        v-model="draft.content"
        rows="3"
        placeholder="分享一个温暖时刻、一件善意小事，或此刻想说的话…（将以你的名字发布）"
        class="w-full p-3 border border-[#E6EAF0] rounded-lg resize-y text-[16px] focus:outline-none focus:border-[#345B8E] min-h-[44px]"
      ></textarea>
      <div class="flex items-center justify-between mt-3 flex-wrap gap-3">
        <p class="text-[12px] text-[#5A6B7C] m-0">发布人：{{ meName }}</p>
        <button
          @click="publish"
          :disabled="!draft.content.trim() || publishing"
          class="border-0 px-5 py-2 min-h-[44px] bg-[#345B8E] text-white rounded-lg text-[14px] disabled:opacity-50 disabled:cursor-not-allowed transition hover:opacity-90"
        >
          {{ publishing ? '发布中…' : '发布' }}
        </button>
      </div>
    </section>

    <!-- 内容流：手机1列 / 平板2列 / 桌面3列 -->
    <section v-if="!loading" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
      <article
        v-for="post in posts"
        :key="post.id"
        class="bg-white border border-[#E6EAF0] rounded-2xl overflow-hidden flex flex-col"
      >
        <img v-if="post.image" :src="post.image" :alt="post.title" class="w-full h-44 object-cover" loading="lazy" />
        <div class="p-4 flex-1 flex flex-col">
          <div class="flex items-center gap-2 mb-1 flex-wrap">
            <span v-if="post.type === 'auto'" class="text-[11px] text-[#263746] bg-[#F0F4F9] px-2 py-0.5 rounded-md">✨ 今日晴天</span>
            <span v-else-if="post.type === 'xiaomu'" class="text-[11px] text-[#5a8a6a] bg-[#e6efe9] px-2 py-0.5 rounded-md">🌿 小木</span>
            <span v-else class="text-[11px] text-[#345B8E] bg-[#eef4f9] px-2 py-0.5 rounded-md">💛 用户分享</span>
            <span class="text-[11px] text-[#5A6B7C]">{{ post.author }}</span>
          </div>
          <h3 class="text-[16px] font-bold text-[#263746] m-0 leading-snug">{{ post.title }}</h3>
          <p class="text-[13px] text-[#5a6b7c] mt-1 flex-1 leading-relaxed m-0">{{ post.content }}</p>

          <div class="flex items-center gap-4 mt-3 text-[13px] text-[#5A6B7C]">
            <FavoriteButton :type="post.type === 'xiaomu' ? 'quote' : 'post'" :id="post.id" :title="post.title" :summary="(post.content||'').slice(0,60)" />
            <button @click="toggleLike(post)" :class="post.liked ? 'text-[#345B8E]' : ''" class="inline-flex items-center justify-center min-h-[44px] min-w-[44px] px-1 transition">❤️ {{ post.likes }}</button>
            <button @click="toggleComments(post)" class="border-0 inline-flex items-center justify-center min-h-[44px] min-w-[44px] px-1 transition">💬 {{ post.comments.length }}</button>
          </div>

          <div v-if="post.showComment" class="mt-3 border-t border-[#E6EAF0] pt-3">
            <div v-for="c in post.comments" :key="c.id" class="text-[12px] text-[#5a6b7c] mb-1">
              <b>{{ c.author }}</b>：{{ c.text }}
            </div>
            <div class="flex gap-2 mt-2">
              <input
                v-model="post.draftComment"
                placeholder="说点温暖的话…"
                class="flex-1 px-2 py-1 border border-[#E6EAF0] rounded text-[16px] focus:outline-none focus:border-[#345B8E] min-h-[44px]"
              />
              <button @click="addComment(post)" class="border-0 px-4 py-1 min-h-[44px] bg-[#345B8E] text-white rounded text-[13px] shrink-0">发送</button>
            </div>
          </div>
        </div>
      </article>
    </section>

    <p v-if="!loading && !posts.length" class="text-center text-[#5A6B7C] py-12 m-0">这里还没有内容，稍后再来看看 ☀️</p>
  </section>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { communityApi } from '../api/community'
import { useAuthStore } from '../stores/auth'
import { useCrisisStore } from '../stores/crisisStore'
import FavoriteButton from '../components/FavoriteButton.vue'

const auth = useAuthStore()
const crisisStore = useCrisisStore()

const meName = computed(() => {
  const u = auth.currentUser
  return (u && (u.name || u.username)) || '我'
})

const loading = ref(true)
const publishing = ref(false)
const posts = ref([])

const draft = ref({ content: '' })

// 将 Supabase 记录映射为页面需要的结构
function normalize(raw) {
  return {
    id: raw.id,
    type: raw.type || 'user',
    category: raw.category || 'general',
    title: raw.title,
    content: raw.content,
    image: raw.image || '',
    author: raw.username || '匿名用户',
    createdAt: raw.created_at,
    isAutoPush: !!raw.is_auto_push,
    likes: 0,
    liked: false,
    comments: [],
    commentsLoaded: false,
    showComment: false,
    draftComment: '',
  }
}

async function loadPosts() {
  loading.value = true
  try {
    const raw = await communityApi.getPosts()
    let list = raw.map(normalize)
    const ids = list.map((p) => p.id)

    // 批量拉取点赞数
    try {
      const likeMap = await communityApi.getLikesBatch(ids)
      list.forEach((p) => (p.likes = likeMap[p.id] || 0))
    } catch (e) {
      console.warn('获取点赞数失败', e)
    }

    // 当前用户已认同状态
    const me = auth.currentUser
    if (me) {
      const myId = me.type === 'github' ? me.username : me.id
      const likedIds = new Set(await communityApi.myLikes(ids, myId))
      list.forEach((p) => (p.liked = likedIds.has(p.id)))
    }

    posts.value = list
  } catch (e) {
    console.error('加载帖子失败', e)
    posts.value = []
  } finally {
    loading.value = false
  }
}

// 兜底懒触发：每日首次打开若今日尚无自动推送，则即时拉取
async function ensureTodayPush() {
  const hasAuto = posts.value.some((p) => p.isAutoPush)
  if (hasAuto) return
  try {
    const res = await communityApi.triggerSunnyPush()
    if (res && res.pushed) {
      await loadPosts() // 重新读取，包含新推送
    }
  } catch (e) {
    console.warn('兜底推送未触发（可忽略，定时任务会补）', e)
  }
}

async function publish() {
  if (!draft.value.content.trim() || publishing.value) return
  publishing.value = true
  try {
    const user = auth.currentUser || { name: meName.value, type: 'guest' }
    const created = await communityApi.addPost({
      title: draft.value.content.slice(0, 20),
      content: draft.value.content,
      user,
      type: 'user',
      category: 'kindness', // 用户分享的内容统一归入「善意」
    })
    // 非阻断：命中高危词则弹援助资源，不阻止内容正常发布
    if (created && created.crisis) crisisStore.open()
    posts.value.unshift(normalize({ ...created, username: user.name || meName.value }))
    draft.value.content = ''
  } catch (e) {
    console.error('发布失败', e)
    alert('发布失败，请稍后再试')
  } finally {
    publishing.value = false
  }
}

async function toggleLike(p) {
  const me = auth.currentUser
  if (!me) {
    alert('请先登录后再认同 ❤️')
    return
  }
  const before = p.liked
  p.liked = !p.liked
  p.likes += p.liked ? 1 : -1
  try {
    await communityApi.toggleLike(p.id, me)
  } catch (e) {
    console.error('认同操作失败', e)
    p.liked = before
    p.likes += before ? 1 : -1
  }
}

// 展开评论区：首次展开时从服务器加载真实评论（#139 修复——
// 旧版列表页 comments 恒为 []，评论只在当场可见，刷新即"消失"）
async function toggleComments(p) {
  p.showComment = !p.showComment
  if (p.showComment && !p.commentsLoaded) {
    try {
      const rows = await communityApi.getComments(p.id)
      p.comments = rows.map((c) => ({ id: c.id, author: c.username || '匿名用户', text: c.content }))
      p.commentsLoaded = true
    } catch (e) {
      console.error('加载评论失败', e)
    }
  }
}

async function addComment(p) {
  const me = auth.currentUser
  if (!me) {
    alert('请先登录后再评论 💬')
    return
  }
  if (!p.draftComment.trim()) return
  try {
    const c = await communityApi.addComment(p.id, p.draftComment, me)
    p.comments.push({ id: c.id, author: c.username || me.name || '我', text: c.content })
    p.commentsLoaded = true
    p.draftComment = ''
  } catch (e) {
    console.error('评论失败', e)
  }
}

onMounted(async () => {
  await loadPosts()
  await ensureTodayPush()
})
</script>

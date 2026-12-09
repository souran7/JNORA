<script setup lang="ts">
import {
  Plus, Trash2, ChevronUp, ChevronDown, GripVertical, PlayCircle, FileText, FileDown,
  BarChart3, Save, Pencil, HelpCircle, ListPlus, GraduationCap
} from 'lucide-vue-next'

useSeoMeta({ title: 'Curriculum builder - Pathway' })
definePageMeta({ middleware: 'staff', layout: 'dashboard' })

const route = useRoute()
const api = useApi()
const { show } = useToast()
const courseId = Number(route.params.id)

const course = ref<any>(null)
const loading = ref(true)

// modals state
const sectionModal = ref<{ open: boolean; id?: number; title: string }>({ open: false, title: '' })
const lessonModal = ref<{ open: boolean; sectionId?: number; editing?: any }>({ open: false })
const lessonForm = ref<any>({})
const quizModal = ref<{ open: boolean; lesson?: any }>({ open: false })
const quiz = ref<any>(null)
const questionModal = ref<{ open: boolean; editing?: any }>({ open: false })
const questionForm = ref<any>({})

const load = async () => {
  loading.value = true
  try { course.value = await api.get<any>(`/teach/courses/${courseId}`) }
  finally { loading.value = false }
}
onMounted(load)

// ---------- sections ----------
const saveSection = async () => {
  const title = sectionModal.value.title.trim()
  if (!title) return show('Section title is required', 'error')
  try {
    if (sectionModal.value.id) {
      await api.put(`/teach/sections/${sectionModal.value.id}`, { title })
      show('Section renamed')
    } else {
      await api.post(`/teach/courses/${courseId}/sections`, { title })
      show('Section added')
    }
    sectionModal.value = { open: false, title: '' }
    await load()
  } catch { /* the api client already showed the error */ }
}

const moveSection = async (id: number, direction: string) => {
  await api.post(`/teach/sections/${id}/move`, { direction })
  await load()
}

// ---------- deletes with undo: hidden at once, removed for real after a few seconds ----------
const pending = ref<null | { kind: 'section' | 'lesson'; id: number; label: string }>(null)
let pendingTimer: ReturnType<typeof setTimeout> | undefined
const commitPending = async () => {
  clearTimeout(pendingTimer)
  const p = pending.value
  if (!p) return
  pending.value = null
  try { await api.del(p.kind === 'section' ? `/teach/sections/${p.id}` : `/teach/lessons/${p.id}`) } finally { await load() }
}
const scheduleDelete = async (kind: 'section' | 'lesson', id: number, label: string) => {
  await commitPending()   // one undo at a time
  pending.value = { kind, id, label }
  pendingTimer = setTimeout(commitPending, 6000)
}
const undoDelete = () => { clearTimeout(pendingTimer); pending.value = null }
onBeforeUnmount(commitPending)
const isHidden = (kind: 'section' | 'lesson', id: number) => pending.value?.kind === kind && pending.value.id === id
const visibleSections = computed(() => (course.value?.sections || []).filter((s: any) => !isHidden('section', s.id)))

const deleteSection = (s: any) => scheduleDelete('section', s.id, `Section "${s.title}" deleted`)

// ---------- lessons ----------
const openLesson = (sectionId: number, editing?: any) => {
  lessonModal.value = { open: true, sectionId, editing }
  lessonForm.value = editing
    ? { title: editing.title, type: editing.type, duration_minutes: editing.duration_minutes, is_preview: editing.is_preview, video_url: editing.video_url || '', file_url: editing.file_url || '', content: editing.content || '', drip_days: editing.drip_days || 0 }
    : { title: '', type: 'video', duration_minutes: 10, is_preview: false, video_url: '', file_url: '', content: '', drip_days: 0 }
}

const videoSource = computed(() => parseVideoUrl(lessonForm.value.video_url))

const saveLesson = async () => {
  const f = { ...lessonForm.value, drip_days: Number(lessonForm.value.drip_days) || 0 }
  if (!f.title.trim()) return show('Lesson title is required', 'error')
  if (f.type === 'video' && f.video_url && !videoSource.value)
    return show('Use a YouTube, Vimeo or direct .mp4 video link', 'error')
  try {
    if (lessonModal.value.editing) {
      await api.put(`/teach/lessons/${lessonModal.value.editing.id}`, f)
      show('Lesson updated')
    } else {
      await api.post(`/teach/sections/${lessonModal.value.sectionId}/lessons`, f)
      show('Lesson added')
    }
    lessonModal.value = { open: false }
    await load()
  } catch { /* the api client already showed the error */ }
}

const moveLesson = async (id: number, direction: string) => {
  await api.post(`/teach/lessons/${id}/move`, { direction })
  await load()
}

const deleteLesson = (l: any) => scheduleDelete('lesson', l.id, `Lesson "${l.title}" deleted`)

// ---------- drag to reorder lessons within a section (the API moves one step at a time) ----------
const drag = ref<null | { sectionId: number; from: number }>(null)
const dropAt = ref<null | { sectionId: number; index: number }>(null)
const reordering = ref(false)
const onDragStart = (e: DragEvent, sectionId: number, index: number) => {
  drag.value = { sectionId, from: index }
  e.dataTransfer?.setData('text/plain', String(index))
  if (e.dataTransfer) e.dataTransfer.effectAllowed = 'move'
}
const onDragOver = (e: DragEvent, sectionId: number, index: number) => {
  if (!drag.value || drag.value.sectionId !== sectionId) return   // lessons stay in their section
  e.preventDefault()
  dropAt.value = { sectionId, index }
}
const onDrop = async (section: any, index: number) => {
  const d = drag.value
  drag.value = null; dropAt.value = null
  if (!d || d.sectionId !== section.id || d.from === index) return
  const lesson = section.lessons[d.from]
  // optimistic: show the new order straight away
  const list = [...section.lessons]; list.splice(index, 0, list.splice(d.from, 1)[0]); section.lessons = list
  reordering.value = true
  try {
    const dir = index > d.from ? 'down' : 'up'
    for (let i = 0; i < Math.abs(index - d.from); i++) await api.post(`/teach/lessons/${lesson.id}/move`, { direction: dir })
  } finally { reordering.value = false; await load() }
}
const onDragEnd = () => { drag.value = null; dropAt.value = null }

// ---------- quiz editor ----------
const emptyQuiz = () => ({ id: undefined, title: '', description: '', time_limit_minutes: null, passing_score: 60, max_attempts: 0, questions: [] })

const openQuiz = async (lesson: any) => {
  quizModal.value = { open: true, lesson }
  quiz.value = emptyQuiz()
  try {
    const res = await api.get<any>(`/teach/lessons/${lesson.id}/quiz`)
    quiz.value = { ...emptyQuiz(), ...res }
  } catch { /* no quiz yet - keep the empty editor */ }
}

const saveQuizMeta = async () => {
  try {
    const res = await api.put<{ id: number }>(`/teach/lessons/${quizModal.value.lesson.id}/quiz`, {
      title: quiz.value?.title || 'Quiz',
      description: quiz.value?.description || null,
      time_limit_minutes: quiz.value?.time_limit_minutes || null,
      passing_score: quiz.value?.passing_score ?? 60,
      max_attempts: quiz.value?.max_attempts ?? 0,
    })
    quiz.value = { ...(quiz.value || emptyQuiz()), id: res.id }
    show('Quiz settings saved')
    await load()
  } catch { /* the api client already showed the error */ }
}

const openQuestion = (editing?: any) => {
  questionModal.value = { open: true, editing }
  questionForm.value = editing
    ? { type: editing.type, text: editing.text, options: [...editing.options], optionsText: editing.options.join('\n'), correct: editing.correct, points: editing.points, explanation: editing.explanation || '' }
    : { type: 'single_choice', text: '', options: [], optionsText: '', correct: [], points: 1, explanation: '' }
}

const qTypeChanged = () => {
  const f = questionForm.value
  if (f.type === 'true_false') { f.optionsText = 'True\nFalse'; f.correct = [] }
  if (f.type === 'short_answer') { f.optionsText = '' }
}

const correctIsIndex = computed(() => ['single_choice', 'true_false'].includes(questionForm.value.type))

const toggleCorrectIndex = (i: number) => {
  const f = questionForm.value
  if (f.type === 'single_choice' || f.type === 'true_false') f.correct = [i]
  else {
    const arr = [...(f.correct || [])]
    const at = arr.indexOf(i)
    at >= 0 ? arr.splice(at, 1) : arr.push(i)
    f.correct = arr.sort()
  }
}

const saveQuestion = async () => {
  const f = questionForm.value
  if (!f.text.trim()) return show('Question text is required', 'error')
  const options = f.type === 'short_answer' ? [] : f.optionsText.split('\n').map((o: string) => o.trim()).filter(Boolean)
  let correct: any
  if (f.type === 'short_answer') {
    correct = f.correctText ? f.correctText.split('\n').map((c: string) => c.trim()).filter(Boolean) : (Array.isArray(f.correct) ? f.correct : [])
  } else {
    correct = (f.correct || []).filter((c: any) => typeof c === 'number')
  }
  if (!correct.length) return show('Mark the correct answer(s) or accepted answers', 'error')
  const payload = { type: f.type, text: f.text, options, correct, points: Number(f.points) || 1, explanation: f.explanation || null }
  try {
    if (questionModal.value.editing) {
      await api.put(`/teach/questions/${questionModal.value.editing.id}`, payload)
      show('Question updated')
    } else {
      await api.post(`/teach/quizzes/${quiz.value.id}/questions`, payload)
      show('Question added')
    }
    questionModal.value = { open: false }
    await openQuiz(quizModal.value.lesson)
  } catch { /* the api client already showed the error */ }
}

const deleteQuestion = async (id: number) => {
  if (!confirm('Delete this question?')) return
  await api.del(`/teach/questions/${id}`)
  await openQuiz(quizModal.value.lesson)
}

const letter = (i: number) => String.fromCharCode(65 + i)
</script>

<template>
  <div>
    <div class="mb-6">
      <h1 class="text-2xl font-extrabold text-slate-900">Curriculum builder</h1>
      <p class="text-slate-500 mt-1">{{ course?.title }} - {{ course?.lesson_count }} lessons · {{ course?.sections.length }} sections</p>
    </div>

    <div v-if="loading" class="space-y-4"><div v-for="i in 3" :key="i" class="card h-16 animate-pulse" /></div>

    <div v-else class="space-y-4 max-w-4xl">
      <p class="text-sm text-slate-600 -mt-1">Drag lessons by their handle to reorder them within a section.</p>
      <div v-for="(s, si) in visibleSections" :key="s.id" class="card overflow-visible">
        <div class="flex items-center gap-2 px-4 py-3 bg-slate-50 border-b border-slate-100 rounded-t-xl">
          <GraduationCap class="w-4.5 h-4.5 text-brand-600 shrink-0" />
          <h3 class="font-bold text-slate-800 flex-1 min-w-0 truncate">{{ si + 1 }}. {{ s.title }}</h3>
          <span v-if="reordering" class="text-xs text-slate-500">Saving order…</span>
          <button class="btn-ghost text-sm !px-2.5 shrink-0" @click="sectionModal = { open: true, id: s.id, title: s.title }"><Pencil class="w-4 h-4" /> Rename</button>
          <RowMenu :label="`More actions for section ${s.title}`" :items="[
            { label: 'Move section up', icon: ChevronUp, disabled: si === 0, action: () => moveSection(s.id, 'up') },
            { label: 'Move section down', icon: ChevronDown, disabled: si === visibleSections.length - 1, action: () => moveSection(s.id, 'down') },
            { label: 'Delete section', icon: Trash2, danger: true, action: () => deleteSection(s) },
          ]" />
        </div>

        <div class="divide-y divide-slate-50">
          <div v-for="(l, li) in s.lessons" v-show="!isHidden('lesson', l.id)" :key="l.id"
            class="flex items-center gap-3 pl-2 pr-3 py-2.5 hover:bg-slate-50 transition"
            :class="[drag?.sectionId === s.id && drag.from === li ? 'opacity-40' : '', dropAt?.sectionId === s.id && dropAt.index === li && drag?.from !== li ? 'shadow-[inset_0_2px_0_#6366f1]' : '']"
            draggable="true" @dragstart="onDragStart($event, s.id, li)" @dragover="onDragOver($event, s.id, li)" @drop.prevent="onDrop(s, li)" @dragend="onDragEnd">
            <span class="cursor-grab active:cursor-grabbing text-slate-400 hover:text-slate-700 p-1" aria-hidden="true" title="Drag to reorder"><GripVertical class="w-4 h-4" /></span>
            <component :is="l.type === 'video' ? PlayCircle : l.type === 'quiz' ? BarChart3 : l.type === 'file' ? FileDown : FileText"
              class="w-4.5 h-4.5 shrink-0" :class="l.type === 'quiz' ? 'text-violet-500' : 'text-brand-600'" />
            <div class="flex-1 min-w-0">
              <div class="text-sm font-medium text-slate-700 truncate">{{ l.title }}
                <span v-if="l.is_preview" class="badge bg-brand-50 text-brand-700 ml-1.5">Preview</span>
              </div>
              <div class="text-xs text-slate-500"><span class="capitalize">{{ l.type }}</span> · {{ fmtMinutes(l.duration_minutes) }}<span v-if="l.drip_days" class="text-amber-600"> · unlocks day {{ l.drip_days }}</span></div>
            </div>
            <button v-if="l.type === 'quiz'" @click="openQuiz(l)"
              class="btn-ghost text-xs !px-2.5 text-violet-700 hover:bg-violet-50 shrink-0">
              <HelpCircle class="w-3.5 h-3.5" /> Quiz
            </button>
            <button class="btn-ghost text-sm !px-2.5 shrink-0" :aria-label="`Edit ${l.title}`" @click="openLesson(s.id, l)"><Pencil class="w-4 h-4" /> <span class="hidden sm:inline">Edit</span></button>
            <RowMenu :label="`More actions for ${l.title}`" :items="[
              { label: 'Move up', icon: ChevronUp, disabled: li === 0, action: () => moveLesson(l.id, 'up') },
              { label: 'Move down', icon: ChevronDown, disabled: li === s.lessons.length - 1, action: () => moveLesson(l.id, 'down') },
              { label: 'Delete lesson', icon: Trash2, danger: true, action: () => deleteLesson(l) },
            ]" />
          </div>
        </div>

        <div class="px-4 py-3">
          <button class="text-sm font-semibold text-brand-700 hover:bg-brand-50 rounded-lg px-3 py-2 transition flex items-center gap-1.5"
            @click="openLesson(s.id)">
            <Plus class="w-4 h-4" /> Add lesson
          </button>
        </div>
      </div>

      <button class="w-full border-2 border-dashed border-slate-300 rounded-xl py-4 text-sm font-semibold text-slate-500 hover:border-brand-400 hover:text-brand-700 transition flex items-center justify-center gap-2"
        @click="sectionModal = { open: true, title: '' }">
        <Plus class="w-4.5 h-4.5" /> Add section
      </button>

      <div v-if="course.status !== 'published'" class="pt-2">
        <NuxtLink :to="`/teach/courses/${courseId}/edit`" class="btn-primary">
          <Save class="w-4 h-4" /> Review & publish course
        </NuxtLink>
      </div>
    </div>

    <!-- section modal -->
    <Modal :open="sectionModal.open" :title="sectionModal.id ? 'Rename section' : 'Add section'" @close="sectionModal = { open: false, title: '' }">
      <input v-model="sectionModal.title" class="input" placeholder="Section title" @keyup.enter="saveSection" />
      <template #footer>
        <div class="mt-5 flex justify-end gap-2">
          <button class="btn-secondary" @click="sectionModal = { open: false, title: '' }">Cancel</button>
          <button class="btn-primary" @click="saveSection">Save</button>
        </div>
      </template>
    </Modal>

    <!-- lesson modal -->
    <Modal :open="lessonModal.open" :title="lessonModal.editing ? 'Edit lesson' : 'Add lesson'" :wide="lessonForm.type === 'text'" @close="lessonModal = { open: false }">
      <div class="space-y-4">
        <div>
          <label class="label" for="teach-courses-id-bui-lessonForm-title">Title</label>
          <input id="teach-courses-id-bui-lessonForm-title" v-model="lessonForm.title" class="input" placeholder="Lesson title" />
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="label" for="teach-courses-id-bui-lessonForm-type">Type</label>
            <select id="teach-courses-id-bui-lessonForm-type" v-model="lessonForm.type" class="input">
              <option value="video">Video</option>
              <option value="text">Text</option>
              <option value="file">File download</option>
              <option value="quiz">Quiz</option>
            </select>
          </div>
          <div>
            <label class="label" for="teach-courses-id-bui-lessonForm-duration_minutes">Duration (min)</label>
            <input id="teach-courses-id-bui-lessonForm-duration_minutes" v-model.number="lessonForm.duration_minutes" type="number" min="1" class="input" />
          </div>
        </div>
        <div v-if="lessonForm.type === 'video'">
          <label class="label" for="teach-courses-id-bui-lessonForm-video_url">Video link</label>
          <input id="teach-courses-id-bui-lessonForm-video_url" v-model="lessonForm.video_url" class="input" placeholder="https://www.youtube.com/watch?v=… or https://vimeo.com/… or .mp4" />
          <p v-if="lessonForm.video_url && videoSource" class="text-xs text-brand-700 mt-1">
            ✓ {{ videoKindLabel(videoSource) }} video detected. Students watch it inside Pathway only - no download or YouTube/Vimeo links.
          </p>
          <p v-else-if="lessonForm.video_url" class="text-xs text-rose-600 mt-1">Unrecognised link. Paste a YouTube, Vimeo or direct .mp4/.webm link.</p>
          <p v-else class="text-xs text-slate-500 mt-1">Paste any normal YouTube or Vimeo link, or a direct video file link.</p>
          <div v-if="videoSource" class="mt-3"><VideoPlayer :url="lessonForm.video_url" /></div>
        </div>
        <div v-if="lessonForm.type === 'file'">
          <label class="label" for="teach-courses-id-bui-lessonForm-file_url">File URL (upload via Media, or paste link)</label>
          <input id="teach-courses-id-bui-lessonForm-file_url" v-model="lessonForm.file_url" class="input" placeholder="/api/media/files/…" />
        </div>
        <div v-if="lessonForm.type === 'text'">
          <label class="label">Content</label>
          <ClientOnly>
            <RichEditor v-model="lessonForm.content" placeholder="Write the lesson: headings, lists, links, images, code…" />
          </ClientOnly>
        </div>
        <div>
          <label class="label">Release (drip)</label>
          <div class="flex items-center gap-2">
            <span class="text-sm text-slate-600">Unlock</span>
            <input v-model.number="lessonForm.drip_days" type="number" min="0" max="3650" class="input !w-24" />
            <span class="text-sm text-slate-600">days after a student enrolls</span>
          </div>
          <p class="text-xs text-slate-500 mt-1">0 = available immediately.</p>
        </div>
        <label class="flex items-center gap-2 text-sm text-slate-600">
          <input v-model="lessonForm.is_preview" type="checkbox" class="rounded accent-brand-600" />
          Free preview (visible to non-enrolled visitors)
        </label>
      </div>
      <template #footer>
        <div class="mt-5 flex justify-end gap-2">
          <button class="btn-secondary" @click="lessonModal = { open: false }">Cancel</button>
          <button class="btn-primary" @click="saveLesson">Save lesson</button>
        </div>
      </template>
    </Modal>

    <!-- quiz editor modal -->
    <Modal :open="quizModal.open" :title="`Quiz · ${quizModal.lesson?.title || ''}`" wide @close="quizModal = { open: false }">
      <div v-if="!quiz?.id" class="text-sm text-slate-500 mb-4">
        No quiz configured for this lesson yet. Set the settings below and save to create it.
      </div>
      <div class="space-y-4">
        <div class="grid sm:grid-cols-2 gap-3">
          <div>
            <label class="label" for="teach-courses-id-bui-quiz-title">Quiz title</label>
            <input id="teach-courses-id-bui-quiz-title" v-model="quiz.title" class="input" placeholder="Quiz" />
          </div>
          <div>
            <label class="label" for="teach-courses-id-bui-quiz-description">Description</label>
            <input id="teach-courses-id-bui-quiz-description" v-model="quiz.description" class="input" placeholder="Optional instructions" />
          </div>
        </div>
        <div class="grid grid-cols-3 gap-3">
          <div>
            <label class="label" for="teach-courses-id-bui-quiz-passing_score">Pass score %</label>
            <input id="teach-courses-id-bui-quiz-passing_score" v-model.number="quiz.passing_score" type="number" min="1" max="100" class="input" />
          </div>
          <div>
            <label class="label" for="teach-courses-id-bui-quiz-max_attempts">Max attempts</label>
            <input id="teach-courses-id-bui-quiz-max_attempts" v-model.number="quiz.max_attempts" type="number" min="0" class="input" placeholder="0 = unlimited" />
          </div>
          <div>
            <label class="label" for="teach-courses-id-bui-quiz-time_limit_minutes">Time limit (min)</label>
            <input id="teach-courses-id-bui-quiz-time_limit_minutes" v-model.number="quiz.time_limit_minutes" type="number" min="0" class="input" placeholder="0 = none" />
          </div>
        </div>
        <button class="btn-secondary text-sm" @click="saveQuizMeta"><Save class="w-4 h-4" /> Save settings</button>

        <div v-if="quiz?.id" class="pt-3 border-t border-slate-100">
          <div class="flex items-center justify-between mb-3">
            <h4 class="font-bold text-slate-800 text-sm">Questions ({{ quiz.questions?.length || 0 }})</h4>
            <button class="btn-primary text-xs" @click="openQuestion()"><ListPlus class="w-3.5 h-3.5" /> Add question</button>
          </div>
          <div class="space-y-2.5">
            <div v-for="(q, qi) in quiz.questions || []" :key="q.id" class="border border-slate-200 rounded-lg p-3.5 flex gap-3">
              <div class="flex-1 min-w-0">
                <p class="text-sm font-semibold text-slate-700">{{ qi + 1 }}. {{ q.text }}</p>
                <p class="text-xs text-slate-500 mt-1 capitalize">{{ q.type.replace('_', ' ') }} · {{ q.points }} pt
                  · correct: {{ q.type === 'short_answer' ? q.correct.join(', ') : q.correct.map((c: number) => letter(c)).join(', ') }}</p>
              </div>
              <button class="p-1.5 rounded hover:bg-slate-100 text-slate-500 shrink-0" @click="openQuestion(q)"><Pencil class="w-4 h-4" /></button>
              <button class="p-1.5 rounded hover:bg-rose-100 text-rose-500 shrink-0" @click="deleteQuestion(q.id)"><Trash2 class="w-4 h-4" /></button>
            </div>
            <p v-if="!quiz.questions?.length" class="text-sm text-slate-500 text-center py-3">No questions yet.</p>
          </div>
        </div>
      </div>
      <template #footer><span /></template>
    </Modal>

    <!-- question modal -->
    <Modal :open="questionModal.open" :title="questionModal.editing ? 'Edit question' : 'Add question'" @close="questionModal = { open: false }">
      <div class="space-y-4">
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="label" for="teach-courses-id-bui-questionForm-type">Type</label>
            <select id="teach-courses-id-bui-questionForm-type" v-model="questionForm.type" class="input" @change="qTypeChanged">
              <option value="single_choice">Single choice</option>
              <option value="multi_choice">Multiple choice</option>
              <option value="true_false">True / False</option>
              <option value="short_answer">Short answer</option>
            </select>
          </div>
          <div>
            <label class="label" for="teach-courses-id-bui-questionForm-points">Points</label>
            <input id="teach-courses-id-bui-questionForm-points" v-model.number="questionForm.points" type="number" min="0.5" step="0.5" class="input" />
          </div>
        </div>
        <div>
          <label class="label" for="teach-courses-id-bui-questionForm-text">Question text</label>
          <textarea id="teach-courses-id-bui-questionForm-text" v-model="questionForm.text" class="input min-h-[70px]" />
        </div>
        <div v-if="questionForm.type !== 'short_answer'">
          <label class="label" for="teach-courses-id-bui-questionForm-optionsText">Options (one per line)</label>
          <textarea id="teach-courses-id-bui-questionForm-optionsText" v-model="questionForm.optionsText" class="input min-h-[90px] font-mono text-xs"
            :disabled="questionForm.type === 'true_false'" />
        </div>
        <div>
          <label class="label">{{ questionForm.type === 'short_answer' ? 'Accepted answers (one per line, case-insensitive)' : 'Click the correct answer(s)' }}</label>
          <div v-if="correctIsIndex || questionForm.type === 'multi_choice'" class="space-y-1.5">
            <button v-for="(opt, i) in (questionForm.optionsText || '').split('\n').filter((o: string) => o.trim())" :key="i"
              class="w-full flex items-center gap-2.5 rounded-lg border px-3 py-2 text-sm transition text-left"
              :class="(questionForm.correct || []).includes(i) ? 'border-brand-500 bg-brand-50 text-brand-800 font-semibold' : 'border-slate-200 hover:bg-slate-50'"
              @click="toggleCorrectIndex(i)">
              <span class="w-5 h-5 rounded-full border flex items-center justify-center text-xs shrink-0"
                :class="(questionForm.correct || []).includes(i) ? 'bg-brand-600 text-white border-brand-600' : 'text-slate-400'">{{ letter(i) }}</span>
              {{ opt }}
            </button>
          </div>
          <textarea v-else v-model="questionForm.correctText" class="input min-h-[70px] font-mono text-xs" placeholder="paris&#nThe capital of France" />
        </div>
        <div>
          <label class="label" for="teach-courses-id-bui-questionForm-explanation">Explanation (shown after grading)</label>
          <input id="teach-courses-id-bui-questionForm-explanation" v-model="questionForm.explanation" class="input" placeholder="Optional" />
        </div>
      </div>
      <template #footer>
        <div class="mt-5 flex justify-end gap-2">
          <button class="btn-secondary" @click="questionModal = { open: false }">Cancel</button>
          <button class="btn-primary" @click="saveQuestion">Save question</button>
        </div>
      </template>
    </Modal>
    <UndoBar :message="pending?.label || null" @undo="undoDelete" />
  </div>
</template>

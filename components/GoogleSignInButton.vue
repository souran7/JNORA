<script setup lang="ts">
/**
 * Google Sign-In button using Google Identity Services (GIS).
 * When GOOGLE_CLIENT_ID is configured on the API, renders Google's official button and signs in
 * via POST /api/auth/google; otherwise displays a matching button explaining how to enable it.
 */
const props = withDefaults(defineProps<{
  mode?: 'signin' | 'signup'
  role?: 'student' | 'instructor'
  redirect?: string
  disabled?: boolean
}>(), { mode: 'signin', role: 'student' })

const auth = useAuth()
const router = useRouter()
const { show } = useToast()
const { config, load: loadPlatform } = usePlatform()

const buttonBox = ref<HTMLElement | null>(null)
const gsiReady = ref(false)
const busy = ref(false)

let gsiScriptPromise: Promise<void> | null = null
const ensureGsiScript = (): Promise<void> => {
  if ((window as any).google?.accounts?.id) return Promise.resolve()
  if (gsiScriptPromise) return gsiScriptPromise
  gsiScriptPromise = new Promise((resolve, reject) => {
    const existing = document.querySelector<HTMLScriptElement>('script[src="https://accounts.google.com/gsi/client"]')
    if (existing) {
      existing.addEventListener('load', () => resolve(), { once: true })
      existing.addEventListener('error', () => reject(new Error('Failed to load Google Sign-In')), { once: true })
      return
    }
    const s = document.createElement('script')
    s.src = 'https://accounts.google.com/gsi/client'
    s.async = true
    s.defer = true
    s.onload = () => resolve()
    s.onerror = () => reject(new Error('Failed to load Google Sign-In'))
    document.head.appendChild(s)
  })
  return gsiScriptPromise
}

const onCredential = async (response: { credential?: string }) => {
  if (!response?.credential || busy.value || props.disabled) return
  busy.value = true
  try {
    const selectedRole = props.role || 'student'
    const user = await auth.googleAuth(response.credential, selectedRole)
    if (props.mode === 'signup' && user.instructor_requested) {
      show(`Welcome, ${user.full_name.split(' ')[0]}! An admin will review your instructor request - you can start learning meanwhile.`)
    } else if (props.mode === 'signup') {
      show(`Welcome to JNORA, ${user.full_name.split(' ')[0]}!`)
    } else {
      show(`Welcome back, ${user.full_name.split(' ')[0]}!`)
    }
    router.push(props.redirect || auth.homeFor(user))
  } catch (e: any) {
    show(e?.data?.detail || 'Google sign-in failed', 'error')
  } finally {
    busy.value = false
  }
}

const initGsi = async () => {
  const clientId = config.value.google_client_id?.trim()
  if (!import.meta.client || !clientId || !buttonBox.value) {
    gsiReady.value = false
    return
  }
  try {
    await ensureGsiScript()
    const google = (window as any).google
    if (!google?.accounts?.id || !buttonBox.value) return
    google.accounts.id.initialize({
      client_id: clientId,
      callback: onCredential,
    })
    buttonBox.value.innerHTML = ''
    const width = Math.min(Math.max(buttonBox.value.clientWidth || 384, 240), 400)
    google.accounts.id.renderButton(buttonBox.value, {
      theme: 'outline',
      size: 'large',
      width,
      text: props.mode === 'signup' ? 'signup_with' : 'continue_with',
      logo_alignment: 'center',
      shape: 'rectangular',
    })
    gsiReady.value = true
  } catch {
    gsiReady.value = false
  }
}

const handleFallbackClick = () => {
  if (props.disabled || busy.value) return
  if (!config.value.google_client_id?.trim()) {
    show('Google Sign-In is not enabled yet. Set GOOGLE_CLIENT_ID in the API .env to activate it.', 'info')
    return
  }
  initGsi()
}

onMounted(async () => {
  await loadPlatform()
  await initGsi()
})

watch(() => config.value.google_client_id, () => {
  initGsi()
})
</script>

<template>
  <div class="space-y-4">
    <div class="relative flex items-center">
      <div class="flex-grow border-t border-slate-200 dark:border-slate-700" />
      <span class="px-3 text-xs font-medium uppercase tracking-wider text-slate-500">or</span>
      <div class="flex-grow border-t border-slate-200 dark:border-slate-700" />
    </div>

    <div class="relative w-full">
      <div
        v-show="gsiReady"
        ref="buttonBox"
        class="flex justify-center min-h-[42px]"
        :class="(busy || disabled) && 'pointer-events-none opacity-60'"
      />

      <button
        v-if="!gsiReady"
        type="button"
        :disabled="busy || disabled"
        class="w-full rounded-xl border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-900 hover:bg-slate-50 dark:hover:bg-slate-800 px-4 py-2.5 text-sm font-semibold text-slate-700 dark:text-slate-100 flex items-center justify-center gap-3 transition shadow-sm disabled:opacity-60"
        @click="handleFallbackClick"
      >
        <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" aria-hidden="true">
          <path fill="#4285F4" d="M23.745 12.27c0-.7-.06-1.4-.19-2.07H12v4.51h6.6c-.29 1.52-1.14 2.82-2.4 3.68v3.05h3.88c2.27-2.09 3.665-5.17 3.665-9.17Z" />
          <path fill="#34A853" d="M12 24c3.24 0 5.95-1.08 7.93-2.91l-3.88-3.05c-1.08.72-2.45 1.16-4.05 1.16-3.12 0-5.77-2.11-6.72-4.96H1.29v3.14C3.26 21.3 7.37 24 12 24Z" />
          <path fill="#FBBC05" d="M5.28 14.24c-.24-.72-.38-1.49-.38-2.24s.14-1.52.38-2.24V6.62H1.29C.47 8.24 0 10.06 0 12s.47 3.76 1.29 5.38l3.99-3.14Z" />
          <path fill="#EA4335" d="M12 4.75c1.77 0 3.35.61 4.6 1.8l3.42-3.42C17.95 1.19 15.24 0 12 0 7.37 0 3.26 2.7 1.29 6.62l3.99 3.14c.95-2.85 3.6-4.96 6.72-4.96Z" />
        </svg>
        <span>{{ busy ? 'Connecting to Google…' : (mode === 'signup' ? 'Sign up with Google' : 'Continue with Google') }}</span>
      </button>
    </div>
  </div>
</template>

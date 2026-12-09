<script setup lang="ts">
const theme = useTheme()
const auth = useAuth()
const route = useRoute()

// On SSR, expired access cookies can't be refreshed so protected/guest middleware defers to the
// browser. Once fetchMe() finishes refreshing here, re-enforce the active route's role/auth guard.
const enforceRouteAccess = () => {
  const mw = Array.isArray(route.meta.middleware) ? route.meta.middleware : [route.meta.middleware]
  if (!auth.user.value && (mw.includes('auth') || mw.includes('admin') || mw.includes('staff'))) {
    return navigateTo({ path: '/login', query: { redirect: route.fullPath } })
  }
  if (mw.includes('admin') && !auth.isAdmin.value) {
    return navigateTo(auth.homeFor(auth.user.value))
  }
  if (mw.includes('staff') && !auth.isInstructor.value) {
    return navigateTo('/dashboard')
  }
  if (mw.includes('guest') && auth.user.value) {
    return navigateTo(auth.homeFor(auth.user.value))
  }
}

onMounted(async () => {
  theme.init()
  // Restore the signed-in user on hard reloads of pages without route
  // middleware, so the header reflects the real session everywhere.
  if (!auth.user.value) {
    await auth.fetchMe()
    await enforceRouteAccess()
  }
})
</script>

<template>
  <div>
    <NuxtLayout>
      <NuxtPage />
    </NuxtLayout>
    <ToastHost />
  </div>
</template>

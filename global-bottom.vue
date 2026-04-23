<template>
  <div class="absolute bottom-4 left-6 text-xs text-gray-400 pointer-events-none">
    {{ $slidev.nav.currentPage }} / {{ $slidev.nav.total }}
  </div>
  <img
    src="/images/enforceshield.png"
    class="absolute bottom-4 right-6 w-28 pointer-events-none dark:hidden"
  />
  <img
    src="/images/enforceshield_logo_white.png"
    class="absolute bottom-4 right-6 w-28 pointer-events-none hidden dark:block"
  />
</template>

<script setup>
import {
  darkTheme,
} from 'naive-ui'
import { computed, onMounted, watchEffect } from 'vue'
import { useHead } from '@unhead/vue'
import { useI18n } from 'vue-i18n'
import { useGlobalState } from './store'
import { useIsMobile } from './utils/composables'
import Header from './views/Header.vue';
import Footer from './views/Footer.vue';
import { api } from './api'
import { getNaiveLocaleConfig } from './i18n/naive-locale'
import { DEFAULT_LOCALE, isSupportedLocale } from './i18n/utils'
import { APP_CONFIG } from './config'

const {
  isDark, loading, useSideMargin, telegramApp, isTelegram
} = useGlobalState()
const adClient = APP_CONFIG.GOOGLE_AD_CLIENT;
const adSlot = APP_CONFIG.GOOGLE_AD_SLOT;
const { locale } = useI18n({ useScope: 'global' });
const theme = computed(() => isDark.value ? darkTheme : null)
// Neo-brutalist light theme: palette only (colors / radii). The heavy
// lifting (3px borders, hard shadows) lives in styles/neo-brutalist.css.
// Type colors are darkened variants so Naive's own tinted text stays
// readable; the bright accent fills are painted by the CSS file.
const neoBrutalistThemeOverrides = {
  common: {
    primaryColor: '#111111',
    primaryColorHover: '#333333',
    primaryColorPressed: '#000000',
    primaryColorSuppl: '#111111',
    infoColor: '#3b6fd4',
    infoColorHover: '#2f5cb8',
    infoColorPressed: '#274e9e',
    infoColorSuppl: '#3b6fd4',
    successColor: '#1e9e6a',
    successColorHover: '#188a5b',
    successColorPressed: '#14754d',
    successColorSuppl: '#1e9e6a',
    warningColor: '#b8860b',
    warningColorHover: '#9a7209',
    warningColorPressed: '#7d5d07',
    warningColorSuppl: '#b8860b',
    errorColor: '#e5487b',
    errorColorHover: '#cf3a6a',
    errorColorPressed: '#b92f59',
    errorColorSuppl: '#e5487b',
    borderRadius: '12px',
    borderRadiusSmall: '10px',
    fontWeightStrong: '700',
  },
  Button: {
    borderRadiusMedium: '12px',
    borderRadiusSmall: '10px',
    fontWeight: '700',
  },
  Card: {
    borderRadius: '16px',
  },
  Input: {
    borderRadius: '12px',
  },
}
// Neo-brutalist dark theme: same radii/weights as the light variant; type
// colors are bright accent variants so Naive's own tinted text stays
// readable on the dark background (the light variant uses darkened
// variants for the same reason).
const neoBrutalistDarkThemeOverrides = {
  common: {
    primaryColor: '#ffd21f',
    primaryColorHover: '#ffe97a',
    primaryColorPressed: '#e0b400',
    primaryColorSuppl: '#ffd21f',
    infoColor: '#8fb8ff',
    infoColorHover: '#a9c6ff',
    infoColorPressed: '#6f9ef5',
    infoColorSuppl: '#8fb8ff',
    successColor: '#7fe7d2',
    successColorHover: '#9deedd',
    successColorPressed: '#5ccbb4',
    successColorSuppl: '#7fe7d2',
    warningColor: '#ffd21f',
    warningColorHover: '#ffe97a',
    warningColorPressed: '#e0b400',
    warningColorSuppl: '#ffd21f',
    errorColor: '#ff6fa5',
    errorColorHover: '#ff8fb8',
    errorColorPressed: '#e5497f',
    errorColorSuppl: '#ff6fa5',
    borderRadius: '12px',
    borderRadiusSmall: '10px',
    fontWeightStrong: '700',
  },
  Button: {
    borderRadiusMedium: '12px',
    borderRadiusSmall: '10px',
    fontWeight: '700',
  },
  Card: {
    borderRadius: '16px',
  },
  Input: {
    borderRadius: '12px',
  },
}
const themeOverrides = computed(() => isDark.value ? neoBrutalistDarkThemeOverrides : neoBrutalistThemeOverrides)
const localeConfig = computed(() => getNaiveLocaleConfig(isSupportedLocale(locale.value) ? locale.value : DEFAULT_LOCALE))
const isMobile = useIsMobile()
const showSideMargin = computed(() => !isMobile.value && useSideMargin.value);
const showAd = computed(() => !isMobile.value && adClient && adSlot);
const gridMaxCols = computed(() => showAd.value ? 8 : 12);

watchEffect(() => {
  if (typeof document === 'undefined') return
  document.documentElement.lang = isSupportedLocale(locale.value) ? locale.value : DEFAULT_LOCALE
  // Neo-brutalist look applies to both themes now (see
  // styles/neo-brutalist.css); the html class scopes the palette.
  document.documentElement.classList.toggle('nb-light', !isDark.value)
  document.documentElement.classList.toggle('nb-dark', isDark.value)
})

if (showAd.value) {
  useHead({
    script: [{
      src: `https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=${adClient}`,
      async: true,
      crossorigin: 'anonymous',
    }],
  })
}

onMounted(async () => {
  try {
    await api.getUserSettings();
  } catch (error) {
    console.error(error);
  }

  const token = APP_CONFIG.CF_WEB_ANALY_TOKEN;

  const exist = document.querySelector('script[src="https://static.cloudflareinsights.com/beacon.min.js"]') !== null
  if (token && !exist) {
    const script = document.createElement('script');
    script.defer = true;
    script.src = 'https://static.cloudflareinsights.com/beacon.min.js';
    script.dataset.cfBeacon = `{ token: ${token} }`;
    document.body.appendChild(script);
  }

  // check if google ad is enabled
  if (showAd.value) {
    (window.adsbygoogle = window.adsbygoogle || []).push({});
    (window.adsbygoogle = window.adsbygoogle || []).push({});
  }


  // check if telegram is enabled
  const enableTelegram = APP_CONFIG.IS_TELEGRAM;
  if (
    (typeof enableTelegram === 'boolean' && enableTelegram === true)
    ||
    (typeof enableTelegram === 'string' && enableTelegram === 'true')
  ) {
    await new Promise((resolve, reject) => {
      const script = document.createElement('script');
      script.src = 'https://telegram.org/js/telegram-web-app.js';
      script.onload = resolve;
      script.onerror = reject;
      document.body.appendChild(script);
    });
    telegramApp.value = window.Telegram?.WebApp || {};
    isTelegram.value = !!window.Telegram?.WebApp?.initData;
  }
});
</script>

<template>
  <n-config-provider :locale="localeConfig.locale" :date-locale="localeConfig.dateLocale" :theme="theme" :theme-overrides="themeOverrides">
    <n-global-style />
    <n-spin description="loading..." :show="loading">
      <n-notification-provider container-style="margin-top: 60px;">
        <n-message-provider container-style="margin-top: 20px;">
          <n-grid x-gap="12" :cols="gridMaxCols">
            <n-gi v-if="showSideMargin" span="1">
              <div class="side" v-if="showAd">
                <ins class="adsbygoogle" style="display:block" :data-ad-client="adClient" :data-ad-slot="adSlot"
                  data-ad-format="auto" data-full-width-responsive="true"></ins>
              </div>
            </n-gi>
            <n-gi :span="!showSideMargin ? gridMaxCols : (gridMaxCols - 2)">
              <div class="main">
                <n-space vertical>
                  <n-layout style="min-height: 80vh;">
                    <Header />
                    <router-view></router-view>
                  </n-layout>
                  <Footer />
                </n-space>
              </div>
            </n-gi>
            <n-gi v-if="showSideMargin" span="1">
              <div class="side" v-if="showAd">
                <ins class="adsbygoogle" style="display:block" :data-ad-client="adClient" :data-ad-slot="adSlot"
                  data-ad-format="auto" data-full-width-responsive="true"></ins>
              </div>
            </n-gi>
          </n-grid>
          <n-back-top />
        </n-message-provider>
      </n-notification-provider>
    </n-spin>
  </n-config-provider>
</template>


<style>
.n-switch {
  margin-left: 10px;
  margin-right: 10px;
}

@media (hover: none) and (pointer: coarse) and (max-width: 1024px) {
  :where(input, textarea, select, [contenteditable="true"]) {
    font-size: 16px !important;
  }

  :where(.n-input, .n-input-number, .n-base-selection, .n-input-group-label) {
    --n-font-size: 16px !important;
  }
}
</style>

<style scoped>
.side {
  height: 100vh;
}

.main {
  height: 100vh;
  text-align: center;
}

.n-grid {
  height: 100%;
}

.n-gi {
  height: 100%;
}

.n-space {
  height: 100%;
}
</style>

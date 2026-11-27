<template>
  <Title>{{ $t('source') }} - HyperOS.fans</Title>
  <v-app>
    <div id="top" tabindex="-1"></div>
    <Nav></Nav>
    <main id="main-content" tabindex="-1">
      <v-card elevation="2">
        <v-card-title>{{ $t('source') }}</v-card-title>
        <v-card-text>
          <h2 class="text-h6">1. {{ $t('sources') }}</h2>
          <Space></Space>
          <ul style="margin-left:20px;">
            <li><a href="https://xmfirmwareupdater.com/">XMFirmwareUpdater.com</a></li>
            <li><a href="https://mifirmware.com/">MiFirmware.com</a></li>
            <li><a href="https://new.c.mi.com">{{ $t('gcom') }}</a></li>
            <li><a href="https://coolapk.com">{{ $t('coolapk') }}</a></li>
          </ul>
        </v-card-text>
      </v-card>
      <Space></Space>
      <v-card elevation="2">
        <v-card-text>
          <h2 class="text-h6">2. {{ $t('source-code') }}</h2>
          <ul style="margin-left:20px;">
            <li>Web : <a href="https://github.com/HegeKen/HyperOS.fans">HyperOS.fans</a></li>
            <li> {{ $t('data') }} <a href="https://github.com/HegeKen/miroms">HyperData → miroms</a></li>
          </ul>
        </v-card-text>
      </v-card>
    </main>
    <Space></Space>
    <Footer></Footer>
  </v-app>
</template>


<script>
export default {
  data() {
    return {
      drawer: null,
    }
  },
}
</script>
<script setup>
import { useTheme } from 'vuetify'
const { locale, locales } = useI18n()
const theme = useTheme();
function toggleTheme() {
  theme.change(theme.current.dark ? 'light' : 'dark')
}
</script>

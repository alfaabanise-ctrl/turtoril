<script setup lang="ts">
const { downloadSoftware, trackInstallClick } = useSoftwareDownloads();
const { platform, isInstalled, showIosHelp } = useInstallPrompt();
const config = useRuntimeConfig();

/* ================================================================
 * DOWNLOAD LINKS
 * ================================================================ */

const WINDOWS_LINK =
  "https://drive.google.com/file/d/1w8bfz7ICxqkZLgYQoCT6Li8YfVFn2oO4/view";

// Used only if the server has no release or can't be reached
const ANDROID_FALLBACK_LINK =
  "https://drive.google.com/file/d/145jCsVssLBh-43M0zX9yLPa9AN0iWHM7/view?usp=drivesdk";

/* ================================================================
 * LATEST ANDROID RELEASE (from server)
 * ================================================================ */

interface LatestRelease {
  apkUrl?: string;
  versionName?: string;
  versionCode?: number;
  notes?: string;
}

// Adjust this base if your API prefix differs (e.g. use your useApiFetch base)
const apiBase = (config.public as any).apiBase || "";

const { data: latestRelease } = await useAsyncData<LatestRelease | null>(
  "latest-android-release",
  async () => {
    try {
      const res: any = await $fetch(`${apiBase}/api/app/latest`, {
        query: { platform: "android" },
      });
      // Supports { apkUrl }, { release: { apkUrl } } or { data: { apkUrl } }
      return res?.release ?? res?.data ?? res ?? null;
    } catch {
      return null;
    }
  },
  { server: false, default: () => null },
);

const androidLink = computed(
  () => latestRelease.value?.apkUrl || ANDROID_FALLBACK_LINK,
);

const androidVersion = computed(() => latestRelease.value?.versionName || "");

/* ================================================================
 * STATISTICS
 * ================================================================ */

const stats = [
  { value: "50K+", label: "Practice Questions" },
  { value: "10K+", label: "Students" },
  { value: "20+", label: "Subjects" },
];

/* ================================================================
 * ACTIONS (one per device, every one is tracked)
 * ================================================================ */

/** Android: records the click, then starts the download of the latest APK */
function downloadAndroid() {
  void downloadSoftware("android", androidLink.value);
}

/** Windows: records the click, then starts the download */
function downloadDesktop() {
  void downloadSoftware("windows", WINDOWS_LINK);
}

/** iPhone / iPad: record the click, then open the step-by-step guide */
function openIosGuide() {
  trackInstallClick("ios");
  showIosHelp.value = true;
}

/** Hero and CTA buttons: do the right thing for the visitor's device */
function handleMainAction() {
  if (platform.value === "ios") return openIosGuide();
  if (platform.value === "android") return downloadAndroid();
  return downloadDesktop();
}

/** Label of the hero and CTA buttons */
const mainLabel = computed(() => {
  if (platform.value === "ios") return "Install on iPhone";
  if (platform.value === "android") return "Download for Android";
  if (platform.value === "desktop") return "Download for Desktop";
  return "Download App";
});
</script>

<template>
  <main class="min-h-screen bg-[#f8fafc] font-[Poppins] text-slate-900">

    <!-- =========================================================
         HERO
    ========================================================== -->

    <section
      class="relative min-h-[720px] overflow-hidden bg-cover bg-center bg-no-repeat"
      style="background-image: url('/images/slider5.jpg')"
    >
      <!-- Dark overlay -->
      <div class="absolute inset-0 bg-slate-950/75"></div>

      <!-- Decorative glow -->
      <div
        class="absolute -left-32 top-20 h-96 w-96 rounded-full bg-cyan-500/20 blur-3xl"
      ></div>

      <div
        class="absolute -right-32 bottom-0 h-96 w-96 rounded-full bg-blue-500/20 blur-3xl"
      ></div>

      <Container class="relative z-10">
        <div class="flex min-h-[720px] items-center">
          <div class="w-full max-w-4xl py-20">

            <!-- Badge -->
            <div
              class="mb-7 inline-flex items-center gap-2 rounded-full border border-white/20 bg-white/10 px-4 py-2 text-sm font-medium text-white backdrop-blur-md"
            >
              <span class="relative flex h-2.5 w-2.5">
                <span
                  class="absolute inline-flex h-full w-full animate-ping rounded-full bg-cyan-400 opacity-60"
                ></span>

                <span
                  class="relative inline-flex h-2.5 w-2.5 rounded-full bg-cyan-400"
                ></span>
              </span>

              Smarter way to prepare for exams
            </div>

            <!-- Heading -->
            <h1
              class="max-w-4xl text-5xl font-bold leading-[1.08] tracking-[-0.035em] text-white sm:text-6xl lg:text-7xl"
            >
              Prepare.

              <span class="text-[#18b8e5]">
                Practice.
              </span>

              <br />

              Pass with confidence.
            </h1>

            <!-- Description -->
            <p
              class="mt-7 max-w-2xl text-base font-normal leading-8 text-slate-200 sm:text-lg"
            >
              Your all-in-one examination preparation platform for

              <span class="font-semibold text-white">
                ICAN, JAMB, WAEC
              </span>

              and other professional and academic examinations.
            </p>

            <!-- Buttons -->
            <div class="mt-9 flex flex-col gap-3 sm:flex-row">

              <!-- Main button: changes with the visitor's device -->
              <button
                v-if="!isInstalled"
                type="button"
                @click="handleMainAction"
                class="group inline-flex items-center justify-center gap-3 rounded-xl bg-[#0794bd] px-7 py-4 text-sm font-semibold text-white shadow-xl shadow-cyan-950/20 transition duration-300 hover:-translate-y-1 hover:bg-[#0685aa]"
              >
                {{ mainLabel }}

                <Icon
                  name="lucide:download"
                  class="h-4 w-4 transition-transform duration-300 group-hover:translate-y-0.5"
                />
              </button>

              <NuxtLink
                to="/about"
                class="inline-flex items-center justify-center gap-2 rounded-xl border border-white/20 bg-white/10 px-7 py-4 text-sm font-semibold text-white backdrop-blur-md transition duration-300 hover:-translate-y-1 hover:bg-white/15"
              >
                <Icon
                  name="lucide:play-circle"
                  class="h-4 w-4"
                />

                How it works
              </NuxtLink>

            </div>

            <!-- Stats -->
            <div
              class="mt-14 flex flex-wrap gap-x-12 gap-y-7 border-t border-white/15 pt-8"
            >
              <div
                v-for="stat in stats"
                :key="stat.label"
              >
                <p
                  class="text-2xl font-bold tracking-tight text-white"
                >
                  {{ stat.value }}
                </p>

                <p
                  class="mt-1 text-xs font-medium text-slate-300"
                >
                  {{ stat.label }}
                </p>
              </div>
            </div>

          </div>
        </div>
      </Container>
    </section>

    <!-- =========================================================
         DOWNLOAD APP (only the visitor's own device is shown)
    ========================================================== -->

    <section class="bg-white">
      <Container>
        <div class="py-20 sm:px-10 lg:px-12">

          <!-- Section heading -->
          <div class="mx-auto max-w-3xl text-center">
            <p
              class="text-xs font-bold uppercase tracking-[0.2em] text-[#0794bd]"
            >
              Get the App
            </p>

            <h2
              class="mt-4 text-3xl font-bold tracking-tight text-slate-950 sm:text-4xl lg:text-5xl"
            >
              Take your exam preparation anywhere.
            </h2>

            <p
              class="mx-auto mt-5 max-w-2xl text-sm leading-7 text-slate-500 sm:text-base"
            >
              Get ExamTips for your device and enjoy a faster, more
              convenient examination experience.
            </p>
          </div>

          <div class="mx-auto mt-14 min-h-[320px] max-w-xl">

            <!-- ANDROID -->
            <button
              v-if="platform === 'android'"
              type="button"
              @click="downloadAndroid"
              class="group relative block w-full overflow-hidden rounded-[28px] border border-slate-200 bg-[#f8fafc] p-7 text-left transition-all duration-500 hover:-translate-y-2 hover:border-cyan-200 hover:bg-white hover:shadow-2xl hover:shadow-slate-200/70 sm:p-9"
            >
              <div
                class="relative flex h-16 w-16 items-center justify-center rounded-2xl bg-[#0794bd]/10 text-[#0794bd] transition duration-300 group-hover:bg-[#0794bd] group-hover:text-white"
              >
                <Icon name="lucide:smartphone" class="h-8 w-8" />
              </div>

              <p
                class="relative mt-7 text-xs font-bold uppercase tracking-[0.12em] text-[#0794bd]"
              >
                Mobile Application
              </p>

              <h3 class="relative mt-2 text-2xl font-bold text-slate-950">
                Android App
              </h3>

              <p class="relative mt-4 text-sm leading-7 text-slate-500">
                Take your practice questions and CBT exams with you anywhere.
                Download the ExamTips Android application on your phone.
              </p>

              <div
                class="relative mt-7 inline-flex items-center gap-2 rounded-xl bg-[#0794bd] px-5 py-3 text-sm font-semibold text-white transition duration-300 group-hover:bg-[#0685aa]"
              >
                <Icon name="lucide:download" class="h-4 w-4" />
                Download Android App
              </div>
            </button>

            <!-- IPHONE / IPAD -->
            <button
              v-else-if="platform === 'ios' && !isInstalled"
              type="button"
              @click="openIosGuide"
              class="group relative block w-full overflow-hidden rounded-[28px] border border-slate-200 bg-[#f8fafc] p-7 text-left transition-all duration-500 hover:-translate-y-2 hover:border-cyan-200 hover:bg-white hover:shadow-2xl hover:shadow-slate-200/70 sm:p-9"
            >
              <div
                class="relative flex h-16 w-16 items-center justify-center rounded-2xl bg-[#0794bd]/10 text-[#0794bd] transition duration-300 group-hover:bg-[#0794bd] group-hover:text-white"
              >
                <Icon name="lucide:smartphone" class="h-8 w-8" />
              </div>

              <p
                class="relative mt-7 text-xs font-bold uppercase tracking-[0.12em] text-[#0794bd]"
              >
                Install from Safari
              </p>

              <h3 class="relative mt-2 text-2xl font-bold text-slate-950">
                iPhone &amp; iPad
              </h3>

              <p class="relative mt-4 text-sm leading-7 text-slate-500">
                Add ExamTips to your Home Screen for a full-screen, app-like
                experience on your iPhone or iPad. It takes less than 10
                seconds.
              </p>

              <div
                class="relative mt-7 inline-flex items-center gap-2 rounded-xl bg-[#0794bd] px-5 py-3 text-sm font-semibold text-white transition duration-300 group-hover:bg-[#0685aa]"
              >
                <Icon name="lucide:plus-square" class="h-4 w-4" />
                Install on iPhone
              </div>
            </button>

            <!-- DESKTOP -->
            <button
              v-else-if="platform === 'desktop'"
              type="button"
              @click="downloadDesktop"
              class="group relative block w-full overflow-hidden rounded-[28px] border border-slate-200 bg-[#f8fafc] p-7 text-left transition-all duration-500 hover:-translate-y-2 hover:border-cyan-200 hover:bg-white hover:shadow-2xl hover:shadow-slate-200/70 sm:p-9"
            >
              <div
                class="relative flex h-16 w-16 items-center justify-center rounded-2xl bg-[#0794bd]/10 text-[#0794bd] transition duration-300 group-hover:bg-[#0794bd] group-hover:text-white"
              >
                <Icon name="lucide:monitor-down" class="h-8 w-8" />
              </div>

              <p
                class="relative mt-7 text-xs font-bold uppercase tracking-[0.12em] text-[#0794bd]"
              >
                Windows Application
              </p>

              <h3 class="relative mt-2 text-2xl font-bold text-slate-950">
                Desktop Software
              </h3>

              <p class="relative mt-4 text-sm leading-7 text-slate-500">
                Download the ExamTips desktop application for a faster and
                more reliable examination experience on your Windows
                computer.
              </p>

              <div
                class="relative mt-7 inline-flex items-center gap-2 rounded-xl bg-[#0794bd] px-5 py-3 text-sm font-semibold text-white transition duration-300 group-hover:bg-[#0685aa]"
              >
                <Icon name="lucide:download" class="h-4 w-4" />
                Download for Desktop
              </div>
            </button>

          </div>

        </div>
      </Container>
    </section>

    <!-- =========================================================
         CALL TO ACTION
    ========================================================== -->

    <section class="bg-[#f8fafc]">
      <Container>
        <div class="py-20 sm:px-10 lg:px-12">

          <div
            class="relative overflow-hidden rounded-[32px] bg-[url('/images/01-min.jpeg')] bg-cover bg-center bg-no-repeat shadow-xl"
          >
            <div
              class="relative h-full w-full overflow-hidden bg-[#051f27]/70 px-8 py-14 text-center sm:px-12"
            >
              <!-- Decorative glow -->
              <div
                class="absolute -right-20 -top-20 h-64 w-64 rounded-full bg-white/10 blur-2xl"
              ></div>

              <div
                class="absolute -bottom-20 -left-20 h-64 w-64 rounded-full bg-blue-900/20 blur-2xl"
              ></div>

              <div class="relative">
                <p
                  class="text-xs font-bold uppercase tracking-[0.2em] text-cyan-100"
                >
                  Start preparing today
                </p>

                <h2
                  class="mx-auto mt-4 max-w-2xl text-3xl font-bold text-white sm:text-4xl"
                >
                  Your preparation. Your device. Your success.
                </h2>

                <p
                  class="mx-auto mt-4 max-w-xl text-sm leading-7 text-cyan-50 sm:text-base"
                >
                  Download the ExamTips application and practice
                  your questions wherever you are.
                </p>

                <!-- Main button: changes with the visitor's device -->
                <button
                  v-if="!isInstalled"
                  type="button"
                  @click="handleMainAction"
                  class="mt-8 inline-flex items-center gap-2 rounded-xl bg-white px-7 py-4 text-sm font-semibold text-[#0794bd] shadow-lg transition hover:-translate-y-1 hover:bg-slate-50"
                >
                  {{ mainLabel }}

                  <Icon
                    name="lucide:download"
                    class="h-4 w-4"
                  />
                </button>
              </div>
            </div>
          </div>

        </div>
      </Container>
    </section>

    <!-- iOS install guide (components/IosInstallGuide.vue) -->
    <IosInstallGuide />

  </main>
</template>
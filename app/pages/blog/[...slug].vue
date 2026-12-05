<script setup lang="ts">
const route = useRoute();
const { locale, t } = useI18n();
const localePath = useLocalePath();

const queryPath = computed(() => {
  const path = route.path;
  if (path.startsWith(`/${locale.value}/`) || path === `/${locale.value}`) {
    return path;
  }
  return `/${locale.value}${path}`;
});

const { data: page } = await useAsyncData(`blog-${queryPath.value}`, () =>
  queryCollection("blog").path(queryPath.value).first(),
);
if (!page.value) {
  throw createError({
    statusCode: 404,
    statusMessage: "Page not found",
    fatal: true,
  });
}

const { data: surround } = await useAsyncData(`blog-surround-${queryPath.value}`, () =>
  queryCollectionItemSurroundings("blog", queryPath.value, {
    fields: ["description"],
  }),
);

const resolveBlogLink = (path: string) => {
  const slug = path.replace(/^\/(en|zh)\/blog\//, "").replace(/^blog\//, "");
  return locale.value === "zh" ? `/zh/blog/${slug}` : `/blog/${slug}`;
};

const formattedSurround = computed(() => {
  if (!surround.value) return [];
  return surround.value
    .filter((item): item is NonNullable<typeof item> => !!item)
    .map((item) => {
      const pathStr = (item.path || "") as string;
      const resolvedPath = resolveBlogLink(pathStr);
      return {
        ...item,
        path: resolvedPath,
      };
    });
});

const title = page.value?.seo?.title || page.value?.title;
const description = page.value?.seo?.description || page.value?.description;

useSeoMeta({
  title,
  description,
  ogDescription: description,
  ogTitle: title,
  ogImage: page.value.image,
  twitterImage: page.value.image,
});

const articleLink = computed(() => {
  if (import.meta.client) {
    return window.location.href;
  }

  return route.fullPath;
});

const copyArticleLink = () => {
  copyToClipboard(articleLink.value, t("blog.link_copied"));
};

const formatDate = (dateInput: string | Date) => {
  return new Date(dateInput).toLocaleDateString(locale.value === "zh" ? "zh-CN" : "en-US", {
    year: "numeric",
    month: "short",
    day: "numeric",
  });
};
</script>

<template>
  <UMain class="mt-20 px-2">
    <UContainer class="relative min-h-screen">
      <UPage v-if="page">
        <ULink :to="localePath('/blog')" class="text-sm flex items-center gap-1">
          <UIcon name="i-lucide-chevron-left" />
          {{ $t('blog.back_to_blog') }}
        </ULink>
        <div class="flex flex-col gap-3 mt-8">
          <div class="flex text-xs text-muted items-center justify-center gap-2">
            <span v-if="page.date">
              {{ formatDate(page.date) }}
            </span>
            <span v-if="page.date && page.minRead"> - </span>
            <span v-if="page.minRead">
              {{ $t('blog.min_read', { minutes: page.minRead }) }}
            </span>
          </div>
          <UColorModeImage
            v-if="page.imageDark"
            :light="page.image"
            :dark="page.imageDark"
            :alt="page.title"
            class="rounded-lg w-full aspect-video object-cover object-center"
          />
          <img
            v-else
            :src="page.image"
            :alt="page.title"
            class="rounded-lg w-full aspect-video object-cover object-center"
          >
          <h1 class="text-4xl text-center font-medium max-w-3xl mx-auto mt-4">
            {{ page.title }}
          </h1>
          <p class="text-muted text-center max-w-2xl mx-auto">
            {{ page.description }}
          </p>
          <div class="flex items-center justify-center gap-2 mt-2">
            <UUser
              orientation="vertical"
              color="neutral"
              variant="outline"
              class="justify-center items-center text-center"
              v-bind="page.author"
            />
          </div>
        </div>
        <UPageBody class="max-w-3xl mx-auto">
          <ContentRenderer v-if="page.body" :value="page" />

          <div class="flex items-center justify-end gap-2 text-sm text-muted">
            <UButton
              size="sm"
              variant="link"
              color="neutral"
              :label="$t('blog.copy_link')"
              @click="copyArticleLink"
            />
          </div>
          <UContentSurround :surround="formattedSurround" />
        </UPageBody>
      </UPage>
    </UContainer>
  </UMain>
</template>

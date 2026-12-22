<template>
  <div class="py-10">
    <!-- Loom walkthrough slot: paste a Loom embed URL into loomUrl to show it here -->
    <div v-if="loomUrl" class="content leading-8 mx-10 mb-14">
      <div class="relative" style="padding-bottom: 56.25%; height: 0">
        <iframe
          :src="loomUrl"
          frameborder="0"
          webkitallowfullscreen
          mozallowfullscreen
          allowfullscreen
          class="absolute top-0 left-0 w-full h-full rounded"
        ></iframe>
      </div>
    </div>

    <main
      class="
        min-h-full
        mx-10
        grid grid-flow-row md:grid-cols-2 sm:grid-cols-1
        auto-rows-auto
        gap-10
      "
    >
      <div v-for="p in projects" :key="p.title" class="content w-6/6">
        <p class="italic my-4">{{ p.tag }}</p>

        <a
          :href="p.url"
          target="_blank"
          rel="noopener"
          class="my-4 cursor-pointer text-3xl hover:underline font-semibold"
        >
          {{ p.title }}
        </a>

        <div class="content mt-4 w-5/6">
          <p class="text-lg" v-html="p.description"></p>
        </div>

        <p class="my-3 underline italic">
          <a :href="p.url" target="_blank" rel="noopener" class="cursor-pointer">{{ p.cta }}</a>
        </p>
      </div>
    </main>
  </div>
</template>

<script>
// @ is an alias to /src

export default {
  name: "Work",
  data() {
    return {
      // Paste a Loom embed URL here (e.g. https://www.loom.com/embed/xxxx) to show a walkthrough at the top.
      loomUrl: "",
      projects: [
        {
          title: "EstateEngine",
          tag: "Conversational AI · voice + WhatsApp · Next.js, TypeScript, Supabase, Retell, Meta, Anthropic",
          description:
            "A voice agent that works the buyer enquiries Dubai real estate agencies never got to, qualifies each against the agency's checklist, and books vetted buyers into agents' calendars. Compliance is enforced in the database, not the prompt, with a per-call audit trail.",
          url: "https://getestateengine.com",
          cta: "Visit EstateEngine",
        },
        {
          title: "rag-eval-kit",
          tag: "Open source · TypeScript",
          description:
            "A grounding checker that flags numeric claims no cited source supports, plus an eval harness with pluggable judges and Wilson confidence intervals. Dependency-free core, tested offline.",
          url: "https://github.com/ajmanisameer/rag-eval-kit",
          cta: "View on GitHub",
        },
        {
          title: "rag-grounding-mcp",
          tag: "Open source · MCP server",
          description:
            "An MCP server for retrieval with a deterministic grounding gate that refuses to ship a number no source backs. Tools for retrieve, extract-claims and check-grounding over stdio.",
          url: "https://github.com/ajmanisameer/rag-grounding-mcp",
          cta: "View on GitHub",
        },
        {
          title: "AI engineering case studies",
          tag: "Writing · architecture & decisions",
          description:
            "Sanitized write-ups of the production systems above: the architecture, the evals, and the decisions behind them, with clients and numbers left out.",
          url: "https://github.com/ajmanisameer/ai-portfolio",
          cta: "Read the case studies",
        },
      ],
    };
  },
  components: {},
};
</script>

<style scoped>
</style>

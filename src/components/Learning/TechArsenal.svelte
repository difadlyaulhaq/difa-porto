<script lang="ts">
  import nextjsLogo from '../../assets/about/tech-logos/nextjs-icon.svg';
  import svelteKitLogo from '../../assets/about/tech-logos/svelte.svg';
  import tailwindLogo from '../../assets/about/tech-logos/tailwind.svg';
  import typescriptLogo from '../../assets/about/tech-logos/typescript-svgrepo-com.svg';

  import bunLogo from '../../assets/about/tech-logos/bun.svg';
  import elysiaLogo from '../../assets/about/tech-logos/elysia.svg';
  import postgresqlLogo from '../../assets/about/tech-logos/postgresql-logo-svgrepo-com.svg';
  import drizzleLogo from '../../assets/about/tech-logos/drizzle.svg';

  import dockerLogo from '../../assets/about/tech-logos/docker-svgrepo-com.svg';
  import gitLogo from '../../assets/about/tech-logos/git.svg';
  import azureLogo from '../../assets/about/tech-logos/azure.svg';
  import turborepoLogo from '../../assets/about/tech-logos/turborepo.svg';

  import tensorflowLogo from '../../assets/about/tech-logos/tensorflow-icon.svg';
  import pytorchLogo from '../../assets/about/tech-logos/pytorch.svg';
  import huggingfaceLogo from '../../assets/about/tech-logos/huggingface.svg';
  import pythonLogo from '../../assets/about/tech-logos/python.svg';

  import flutterLogo from '../../assets/about/tech-logos/flutter-svgrepo-com.svg';
  import kotlinLogo from '../../assets/about/tech-logos/kotlin-svgrepo-com.svg';
  import firebaseLogo from '../../assets/about/tech-logos/firebase-icon.svg';
  import capacitorLogo from '../../assets/about/tech-logos/capacitor.svg';

  type Logo = { src: string; name: string };
  type Category = { title: string; description: string; logos: Logo[] };

  const categories: Category[] = [
    {
      title: 'Frontend',
      description: 'Building responsive, accessible interfaces with modern component frameworks, strict typing, and utility-first styling.',
      logos: [
        { src: svelteKitLogo.src, name: 'SvelteKit' },
        { src: nextjsLogo.src, name: 'Next.js' },
        { src: typescriptLogo.src, name: 'TypeScript' },
        { src: tailwindLogo.src, name: 'Tailwind CSS' },
      ],
    },
    {
      title: 'Backend',
      description: 'Designing type-safe APIs, secure authentication flows, and scalable database layers for multi-tenant products.',
      logos: [
        { src: bunLogo.src, name: 'Bun' },
        { src: elysiaLogo.src, name: 'ElysiaJS' },
        { src: postgresqlLogo.src, name: 'PostgreSQL' },
        { src: drizzleLogo.src, name: 'Drizzle ORM' },
      ],
    },
    {
      title: 'Cloud & DevOps',
      description: 'Shipping and maintaining production systems with containerized deployments, CI/CD pipelines, and cloud infrastructure.',
      logos: [
        { src: dockerLogo.src, name: 'Docker' },
        { src: gitLogo.src, name: 'Git' },
        { src: azureLogo.src, name: 'Azure' },
        { src: turborepoLogo.src, name: 'Turborepo' },
      ],
    },
    {
      title: 'AI & Data',
      description: 'Building and integrating deep learning, NLP, and generative AI systems for real-world products.',
      logos: [
        { src: tensorflowLogo.src, name: 'TensorFlow' },
        { src: pytorchLogo.src, name: 'PyTorch' },
        { src: huggingfaceLogo.src, name: 'Hugging Face' },
        { src: pythonLogo.src, name: 'Python' },
      ],
    },
    {
      title: 'Mobile',
      description: 'Developing cross-platform and native mobile applications with real-time data, secure content, and polished UI.',
      logos: [
        { src: flutterLogo.src, name: 'Flutter' },
        { src: kotlinLogo.src, name: 'Kotlin' },
        { src: firebaseLogo.src, name: 'Firebase' },
        { src: capacitorLogo.src, name: 'Capacitor' },
      ],
    },
  ];

  const columns: Category[][] = [
    [categories[0], categories[2]],
    [categories[1], categories[3]],
    [categories[4]],
  ];
</script>

<div class="relative isolate overflow-hidden bg-[#09090b] text-white py-24 md:py-32 border-t border-zinc-900" id="skills">
  <!-- Subtle glowing accents -->
  <div class="absolute top-0 left-1/4 -translate-x-1/2 w-96 h-96 bg-blue-500/10 rounded-full blur-[100px] pointer-events-none"></div>
  <div class="absolute bottom-0 right-1/4 -translate-x-1/2 w-96 h-96 bg-blue-500/10 rounded-full blur-[100px] pointer-events-none"></div>

  <div class="mx-auto max-w-7xl px-6 lg:px-8 relative z-10">
    <div class="text-center mb-20 space-y-4">
      <h2 class="text-4xl md:text-5xl font-black text-white uppercase tracking-tighter relative inline-block">
        Technical Arsenal
        <span class="absolute bottom-[-12px] left-1/2 transform -translate-x-1/2 w-24 h-1 bg-white rounded-full"></span>
      </h2>
      <p class="text-zinc-400 max-w-md mx-auto pt-4 text-sm sm:text-base font-medium">
        The stack I use to build and ship production web, mobile, and AI products.
      </p>
    </div>

    <!-- Bento Masonry Grid -->
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 max-w-6xl mx-auto items-start">
      {#each columns as column}
        <div class="flex flex-col gap-6">
          {#each column as category}
            <div class="bg-[#131316]/90 border border-zinc-800/60 rounded-[24px] p-7 transition-all duration-300 hover:border-zinc-700/80 hover:shadow-[0_10px_30px_rgba(0,0,0,0.5)] flex flex-col gap-6">
              <div class="flex flex-wrap gap-3">
                {#each category.logos as logo}
                  <div
                    class="w-12 h-12 rounded-full bg-white ring-1 ring-black/5 shadow-[0_4px_14px_rgba(0,0,0,0.28)] flex items-center justify-center p-2.5 transition-all duration-300 hover:scale-110 hover:-translate-y-0.5"
                    title={logo.name}
                  >
                    <img
                      src={logo.src}
                      alt={logo.name}
                      class="w-full h-full object-contain"
                      loading="lazy"
                      decoding="async"
                    />
                  </div>
                {/each}
              </div>
              <div class="space-y-2">
                <h3 class="font-bold text-white text-[18px] tracking-wide">{category.title}</h3>
                <p class="text-xs md:text-sm text-zinc-400 leading-relaxed font-medium">{category.description}</p>
              </div>
            </div>
          {/each}
        </div>
      {/each}
    </div>
  </div>
</div>

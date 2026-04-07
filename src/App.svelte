<script lang="ts">
  import { onMount } from "svelte";

  let comicUrl: string | undefined = $state();
  let randomDate: Date | undefined = $state();
  let nextDate: Date | undefined = $state();
  let prevDate: Date | undefined = $state();

  let slug = $state("calvinandhobbes")
  
  let loaded = $state(false)
  
  let comicAspectRatio = $state(3)
  let comicHeight = $state(0)

  function handleImageLoad() {
    loaded = true
  }

  function dateToUrl(date: Date | undefined) {
    return `?slug=${slug}&date=${date?.toISOString().split('T')[0]}`
  }

  function handleKeydown(e: Event & {key: string} ) {
    if (e.key === "ArrowLeft" && prevDate) {
      window.location.assign(dateToUrl(prevDate))
    }
    if (e.key === "ArrowRight" && nextDate) {
      window.location.assign(dateToUrl(nextDate))
    }
  }

  onMount(() => {
    const params = new URLSearchParams(window.location.search);
    const queriedDateString = params.get("date");
    const slugString = params.get("slug")
    
    let queriedDate: Date;
    if (queriedDateString) {
      queriedDate = new Date(queriedDateString + "T00:00:00");
    } else {
      queriedDate = new Date();
    }

    if (slugString) {
      slug = slugString
    }

    fetch(`https://www.gocomics.com/api/service/v2/assets/feature-runs/${slug}?boundaryDates=true
    `).then(async (res: Response) => {
      const response: { dates: string[] } = await res.json();
      const start = new Date(response.dates[0]);
      const end = new Date(response.dates[1]);

      randomDate = new Date(start.getTime() + (end.getTime() - start.getTime()) * Math.random());

      if (queriedDate > end) {
        queriedDate = end
      } else if (queriedDate < start) {
        queriedDate = start
      }

      if (queriedDate > start) {
        prevDate = new Date(queriedDate.getTime());
        prevDate.setDate(prevDate.getDate() - 1)
      }

      if( queriedDate < end ) {
        nextDate = new Date(queriedDate.getTime());
        nextDate.setDate(nextDate.getDate() + 1)
      }
    });

    fetch(
      `https://www.gocomics.com/api/service/v2/assets/recent/${slug}?date=${queriedDate.toISOString().split("T")[0]}`,
    ).then(async (res: Response) => {
      const [response] = (await res.json()) as { url: string, height: number, aspectRatio: number }[];
      comicUrl = response.url;
      comicHeight = response.height;
      comicAspectRatio = response.aspectRatio;
    });

    document.addEventListener("keydown", handleKeydown)

    return () => {
      document.removeEventListener("keydown", handleKeydown)
    }
    
  });
</script>

<div class="w-full h-full flex flex-col justify-center items-center gap-5">
  <div class="max-w-screen overflow-x-auto overflow-y-hidden p-2 max-h-[33vh] sm:max-h-[80vh]" style:height={comicHeight + "px"}>
    <!-- svelte-ignore a11y_missing_attribute -->
    <img class="h-full max-w-none" onload={handleImageLoad} src={comicUrl} hidden={!loaded} style:aspect-ratio|important={comicAspectRatio}/>
    <div class="h-full skeleton" hidden={loaded} style:aspect-ratio|important={comicAspectRatio}></div>
  </div>
  {#if comicUrl}
  <div class="flex flex-row gap-5">
    <!-- svelte-ignore a11y_consider_explicit_label -->
    <a hidden={!prevDate} href={dateToUrl(prevDate)} class="btn btn-ghost btn-square">
      <svg
        xmlns="http://www.w3.org/2000/svg"
        width="20"
        height="20"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        stroke-width="2"
        stroke-linecap="round"
        stroke-linejoin="round"
        class="lucide lucide-arrow-left-icon lucide-arrow-left"
      >
        <path d="m12 19-7-7 7-7" />
        <path d="M19 12H5" />
      </svg>
    </a>
    <!-- this fixes formatting -->
    <a href={dateToUrl(randomDate)} class="btn btn-ghost miranda-sans-400 text-lg">Random</a>
    <!-- svelte-ignore a11y_consider_explicit_label -->
    <a hidden={!nextDate} href={dateToUrl(nextDate)} class="btn btn-ghost btn-square">
      <svg
        xmlns="http://www.w3.org/2000/svg"
        width="20"
        height="20"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        stroke-width="2"
        stroke-linecap="round"
        stroke-linejoin="round"
        class="lucide lucide-arrow-right-icon lucide-arrow-right"
      >
        <path d="M5 12h14" />
        <path d="m12 5 7 7-7 7" />
      </svg>
    </a>
    <!-- this fixes formatting -->
  </div>
  {/if}
</div>

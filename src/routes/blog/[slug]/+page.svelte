<script>
  import { asset, resolve } from '$app/paths';

  let { data } = $props();
  const post = $derived(data.post);
</script>

<main id="main">
    <article class="post">
      <header class="page-head post-head">
        <div class="glow" aria-hidden="true"></div>
        <div class="wrap">
          <p class="kicker"><span class="dot" aria-hidden="true"></span>Booth notes</p>
          <h1>{post.title}</h1>
          <p class="lead">{post.description}</p>
          <p class="post-meta"><span>Sublevel Audio</span><span>{post.date}</span></p>
        </div>
      </header>

      <div class="wrap post-lead">
        <img src="{asset('assets/' + post.cover)}" alt="{post.alt}" width="800" height="600">
      </div>

      <div class="wrap">
        <div class="post-body">
          <post.component />
        </div>
        <a class="link-arrow post-back" href="{resolve('/blog/')}">← Back to the blog</a>
      </div>
    </article>
  </main>

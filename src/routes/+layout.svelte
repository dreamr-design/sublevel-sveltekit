<script>
  import { asset, resolve } from '$app/paths';
  import { page } from '$app/state';
  import { site } from '#lib/site.js';

  let { children } = $props();
</script>

<svelte:head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>{page.data.title}</title>
<meta name="description" content="{page.data.description}">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Funnel+Display:wght@400;500;600&family=Funnel+Sans:wght@400;500&family=Fragment+Mono&display=swap" rel="stylesheet">

<link rel="stylesheet" href="{asset('assets/css/styles.css')}">
<script src="{asset('assets/js/main.js')}" defer></script>
</svelte:head>

<a class="skip" href="#main">Skip to content</a>
  <header class="site-header">
    <div class="wrap header__inner">
      <a class="logo" href="{resolve('/')}" aria-label="Sublevel Audio, home">
        <svg class="logo__mark" viewBox="0 0 24 24" aria-hidden="true"><circle cx="12" cy="12" r="10.5"/><path d="M12 1.5a10.5 10.5 0 0 1 0 21 6 10.5 0 0 0 0-21z"/></svg>
        <span>sublevel</span>
      </a>
      <button class="menu-btn" type="button" aria-controls="nav" aria-expanded="false"><span class="sr-only">Menu</span><span class="menu-btn__bars" aria-hidden="true"></span></button>
      <nav class="nav" id="nav" aria-label="Main">
        <ul>
          <li><a href="{resolve('/')}" aria-current={page.route.id === '/' ? 'page' : undefined}>Sounds</a></li>
          <li><a href="{resolve('/')}#tools">DJ tools</a></li>
          <li><a href="{resolve('/pricing/')}" aria-current={page.route.id === '/pricing' ? 'page' : undefined}>Pricing</a></li>
          <li><a href="{resolve('/about/')}" aria-current={page.route.id === '/about' ? 'page' : undefined}>About</a></li>
          <li><a href="{resolve('/blog/')}" aria-current={['/blog', '/blog/page/[number]'].includes(page.route.id) ? 'page' : undefined}>Blog</a></li>
          <li><a href="{resolve('/contact/')}" aria-current={page.route.id === '/contact' ? 'page' : undefined}>Contact</a></li>
          <li class="nav__cta"><a href="{resolve('/pricing/')}" aria-current={page.route.id === '/pricing' ? 'page' : undefined}>Start with 100 free credits</a></li>
        </ul>
      </nav>
      <a class="btn btn--primary btn--small header__cta" href="{resolve('/pricing/')}">Start free</a>
    </div>
  </header>
{@render children()}
<footer class="site-footer">
    <div class="wrap footer__grid">
      <div class="footer__blurb">
        <a class="logo" href="{resolve('/')}" aria-label="Sublevel Audio, home">
          <svg class="logo__mark" viewBox="0 0 24 24" aria-hidden="true"><circle cx="12" cy="12" r="10.5"/><path d="M12 1.5a10.5 10.5 0 0 1 0 21 6 10.5 0 0 0 0-21z"/></svg>
          <span>sublevel</span>
        </a>
        <p>A label and collective of club producers making royalty-free sample packs and DJ tools. Recorded in Rotterdam and Montréal, after dark.</p>
      </div>
      <div class="footer__col">
        <p class="footer__head">Sounds</p>
        <a href="{resolve('/')}#packs">New packs</a>
        <a href="{resolve('/')}#packs">Genres</a>
        <a href="{resolve('/pricing/')}">Single packs</a>
      </div>
      <div class="footer__col">
        <p class="footer__head">Booth</p>
        <a href="{resolve('/')}#tools">Camelot wheel</a>
        <a href="{resolve('/')}#tools">Key finder</a>
        <a href="{resolve('/')}#tools">Stem splitter</a>
      </div>
      <div class="footer__col">
        <p class="footer__head">Company</p>
        <a href="{resolve('/about/')}">About</a>
        <a href="{resolve('/pricing/')}">Pricing</a>
        <a href="{resolve('/pricing/')}#faq">Licence</a>
        <a href="{resolve('/blog/')}">Blog</a>
        <a href="{resolve('/contact/')}">Contact</a>
      </div>
    </div>
    <div class="wrap footer__base">
      <p>© {new Date().getFullYear()} Sublevel Audio B.V. All sounds royalty-free.</p>
      <p class="mono">Made after dark · 51.92° N</p>
    </div>
    <p class="theme-credit">Free theme by <a href="https://dreamr-design.github.io/dreamr-web" rel="noopener">Dreamr</a>. Built with <a href="https://chatsy.ai" rel="noopener">Chatsy AI chat</a> and <a href="https://slapform.com" rel="noopener">Slapform forms</a>.</p>
  </footer>
{#if site.chatsy_agent_id}
<script src="https://cdn.jsdelivr.net/npm/chatsy@latest/dist/chatsy.min.js" data-agent-id="{site.chatsy_agent_id}" data-button-background-color="#ff5a3c" data-button-text-color="#000000"></script>
{/if}
{#if site.slapform_form_id}
<script src="https://cdn.jsdelivr.net/npm/slapform@latest/dist/slapform.min.js" defer></script>
{/if}

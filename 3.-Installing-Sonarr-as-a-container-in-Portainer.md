<html>
<body>
<!--StartFragment--><p data-start="679" data-end="695" class="">Sonarr gaat dan:</p>
<ul data-start="696" data-end="812">
<li data-start="696" data-end="726" class="">
<p data-start="698" data-end="726" class="">Je downloadclient aansturen.</p>
</li>
<li data-start="727" data-end="762" class="">
<p data-start="729" data-end="762" class="">Wachten tot de download klaar is.</p>
</li>
<li data-start="763" data-end="812" class="">
<p data-start="765" data-end="812" class="">De serie verplaatsen naar <code data-start="791" data-end="811">/data/media/series</code>.</p>
</li>
</ul>
<hr data-start="814" data-end="817" class="">
<h3 data-start="819" data-end="861" class="">🐳 Sonarr container maken in Portainer</h3>
<ol data-start="863" data-end="948">
<li data-start="863" data-end="916" class="">
<p data-start="866" data-end="916" class=""><strong data-start="866" data-end="916">Ga naar Portainer &gt; Containers &gt; Add container</strong></p>
</li>
<li data-start="917" data-end="948" class="">
<p data-start="920" data-end="948" class="">Vul de volgende gegevens in:</p>
</li>
</ol>
<h4 data-start="950" data-end="976" class="">📄 Basisconfiguratie:</h4>
<ul data-start="977" data-end="1094">
<li data-start="977" data-end="997" class="">
<p data-start="979" data-end="997" class=""><strong data-start="979" data-end="988">Name:</strong> <code data-start="989" data-end="997">sonarr</code></p>
</li>
<li data-start="998" data-end="1038" class="">
<p data-start="1000" data-end="1038" class=""><strong data-start="1000" data-end="1010">Image:</strong> <code data-start="1011" data-end="1038">linuxserver/sonarr:latest</code></p>
</li>
<li data-start="1039" data-end="1094" class="">
<p data-start="1041" data-end="1094" class="">Zet <code data-start="1045" data-end="1064">Always pull image</code> aan (optioneel, maar handig).</p>
</li>
</ul>
<h4 data-start="1096" data-end="1112" class="">⚙️ Network:</h4>
<ul data-start="1113" data-end="1230">
<li data-start="1113" data-end="1230" class="">
<p data-start="1115" data-end="1230" class="">Zet netwerk op <code data-start="1130" data-end="1138">bridge</code> of gebruik eventueel een custom netwerk (zodat Sonarr kan praten met je andere containers).</p>
</li>
</ul>
<h4 data-start="1232" data-end="1257" class="">📁 Volumes (Mounts):</h4>
<div class="pointer-events-none relative left-[50%] flex w-[100cqw] translate-x-[-50%] justify-center *:pointer-events-auto"><div class="tableContainer horzScrollShadows">
Container Path | Host Path (voorbeeld)
-- | --
/config | /data/sonarr/config
/downloads | /data/downloads
/tv | /data/media/series

</div></div>
<blockquote data-start="1802" data-end="1862">
<p data-start="1804" data-end="1862" class="">Je kunt <code data-start="1812" data-end="1818">PUID</code> en <code data-start="1822" data-end="1828">PGID</code> checken met <code data-start="1841" data-end="1845">id</code> in een terminal:</p>
</blockquote>
<pre class="overflow-visible!" data-start="1863" data-end="1877"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">bash</div><div class="sticky top-9"><div class="absolute right-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">id</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="1879" data-end="1882" class="">
<h3 data-start="1884" data-end="1911" class="">🔄 In Sonarr instellen:</h3>
<ol data-start="1913" data-end="2335">
<li data-start="1913" data-end="2037" class="">
<p data-start="1916" data-end="1953" class="">Ga naar <code data-start="1924" data-end="1953">Settings &gt; Download Clients</code></p>
<ul data-start="1957" data-end="2037">
<li data-start="1957" data-end="2013" class="">
<p data-start="1959" data-end="2013" class="">Voeg je download client toe (qBittorrent, NZBGet, etc)</p>
</li>
<li data-start="2017" data-end="2037" class="">
<p data-start="2019" data-end="2037" class="">Test de verbinding</p>
</li>
</ul>
</li>
<li data-start="2039" data-end="2171" class="">
<p data-start="2042" data-end="2094" class="">Ga naar <code data-start="2050" data-end="2094">Settings &gt; Media Management &gt; Root Folders</code></p>
<ul data-start="2098" data-end="2171">
<li data-start="2098" data-end="2171" class="">
<p data-start="2100" data-end="2171" class="">Voeg <code data-start="2105" data-end="2110">/tv</code> toe als root folder (wat verwijst naar <code data-start="2150" data-end="2170">/data/media/series</code>)</p>
</li>
</ul>
</li>
<li data-start="2173" data-end="2335" class="">
<p data-start="2176" data-end="2243" class="">Ga naar <code data-start="2184" data-end="2243">Settings &gt; Download Clients &gt; Completed Download Handling</code></p>
<ul data-start="2247" data-end="2335">
<li data-start="2247" data-end="2267" class="">
<p data-start="2249" data-end="2267" class="">Zet <strong data-start="2253" data-end="2263">Enable</strong> aan</p>
</li>
<li data-start="2271" data-end="2335" class="">
<p data-start="2273" data-end="2335" class="">Zet <strong data-start="2277" data-end="2287">Remove</strong> op <strong data-start="2291" data-end="2298">Yes</strong>, tenzij je de downloads wilt bewaren</p>
</li>
</ul>
</li>
</ol>
<hr data-start="2337" data-end="2340" class="">
<h3 data-start="2342" data-end="2376" class="">📦 Bonus: Plex ziet het meteen</h3>
<p data-start="2378" data-end="2464" class="">In Plex moet je de folder <code data-start="2404" data-end="2424">/data/media/series</code> toevoegen als library folder. Zorg dat:</p>
<ul data-start="2465" data-end="2568">
<li data-start="2465" data-end="2516" class="">
<p data-start="2467" data-end="2516" class="">De Plex container toegang heeft tot dezelfde map.</p>
</li>
<li data-start="2517" data-end="2568" class="">
<p data-start="2519" data-end="2568" class="">Beide containers mounten exact dezelfde host-map!</p>
</li>
</ul>
<hr data-start="2570" data-end="2573" class="">
<h3 data-start="2575" data-end="2592" class="">✅ Samengevat:</h3>
<ul data-start="2593" data-end="2758">
<li data-start="2593" data-end="2632" class="">
<p data-start="2595" data-end="2632" class="">Sonarr container draait via Portainer</p>
</li>
<li data-start="2633" data-end="2685" class="">
<p data-start="2635" data-end="2685" class=""><code data-start="2635" data-end="2647">/downloads</code> → waar je download client in schrijft</p>
</li>
<li data-start="2686" data-end="2722" class="">
<p data-start="2688" data-end="2722" class=""><code data-start="2688" data-end="2693">/tv</code> → waar Plex z’n series vindt</p>
</li>
<li data-start="2723" data-end="2758" class="">
<p data-start="2725" data-end="2758" class="">Sonarr handelt het verplaatsen af</p></li></ul><!--EndFragment-->
</body>
</html>
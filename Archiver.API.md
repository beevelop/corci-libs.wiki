<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: Archiver</h1>
<section>
<header>
<h2>
Archiver
</h2>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="Archiver"><span class="type-signature"></span>new Archiver<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Constructor of Archiver
initialises archiver detection</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/beevelop/corci-libs/blob/master/Archiver.js">Archiver.js</a>
<span>, </span>
<a href="https://github.com/beevelop/corci-libs/blob/master/Archiver.js#L20">lineno 20</a>
</li>
</ul></dd>
</dl>
</dd>
</div>
<h3 class="subsection-title">Members</h3>
<dl>
<dt>
<h4 class="name" id="mode"><span class="type-signature"></span>mode<span class="type-signature"> :string</span></h4>
</dt>
<dd>
<div class="description">
<p>Archiver mode: 7z, 7z64, keka7z, unzip</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type">string</span>
</li>
</ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/beevelop/corci-libs/blob/master/Archiver.js">Archiver.js</a>
<span>, </span>
<a href="https://github.com/beevelop/corci-libs/blob/master/Archiver.js#L29">lineno 29</a>
</li>
</ul></dd>
</dl>
</dd>
</dl>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="detectZipArchiver"><span class="type-signature"></span>detectZipArchiver<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Examine which program should be use to modify or extract zip-archives</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/beevelop/corci-libs/blob/master/Archiver.js">Archiver.js</a>
<span>, </span>
<a href="https://github.com/beevelop/corci-libs/blob/master/Archiver.js#L34">lineno 34</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="extractArchive"><span class="type-signature"></span>extractArchive<span class="signature">(build, file, target, opts, done)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Extract a zip-archive</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>build</code></td>
<td class="type">
<span class="param-type">Build</span>
</td>
<td class="description last"><p>the build object</p></td>
</tr>
<tr>
<td class="name"><code>file</code></td>
<td class="type">
<span class="param-type">String</span>
</td>
<td class="description last"><p>path to the zip file</p></td>
</tr>
<tr>
<td class="name"><code>target</code></td>
<td class="type">
<span class="param-type">String</span>
</td>
<td class="description last"><p>path to the target directory</p></td>
</tr>
<tr>
<td class="name"><code>opts</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="description last"><p>additional options for the execution</p></td>
</tr>
<tr>
<td class="name"><code>done</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="description last"><p>callback function</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/beevelop/corci-libs/blob/master/Archiver.js">Archiver.js</a>
<span>, </span>
<a href="https://github.com/beevelop/corci-libs/blob/master/Archiver.js#L126">lineno 126</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="guessZipArchiver"><span class="type-signature"></span>guessZipArchiver<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Tries to guess the 7z or keka7z paths</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/beevelop/corci-libs/blob/master/Archiver.js">Archiver.js</a>
<span>, </span>
<a href="https://github.com/beevelop/corci-libs/blob/master/Archiver.js#L48">lineno 48</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="modifyArchive"><span class="type-signature"></span>modifyArchive<span class="signature">(build, modifier, file, filenames, opts, done)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Modify a zip-archive</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>build</code></td>
<td class="type">
<span class="param-type">Build</span>
</td>
<td class="description last"><p>the build object</p></td>
</tr>
<tr>
<td class="name"><code>modifier</code></td>
<td class="type">
<span class="param-type">String</span>
</td>
<td class="description last"><p>7z modifier flag (e.g. a / e / l)</p></td>
</tr>
<tr>
<td class="name"><code>file</code></td>
<td class="type">
<span class="param-type">String</span>
</td>
<td class="description last"><p>path to the zip file</p></td>
</tr>
<tr>
<td class="name"><code>filenames</code></td>
<td class="type">
<span class="param-type">String</span>
</td>
<td class="description last"><p>space separated list of filenames to remove, add,...</p></td>
</tr>
<tr>
<td class="name"><code>opts</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="description last"><p>additional options for the execution</p></td>
</tr>
<tr>
<td class="name"><code>done</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="description last"><p>callback function</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/beevelop/corci-libs/blob/master/Archiver.js">Archiver.js</a>
<span>, </span>
<a href="https://github.com/beevelop/corci-libs/blob/master/Archiver.js#L81">lineno 81</a>
</li>
</ul></dd>
</dl>
</dd>
</dl>
</article>
</section>
</div>
<br>
<h6><em>Generated with <a href="https://github.com/thlorenz/wicked">wicked</a>.</em></h6>
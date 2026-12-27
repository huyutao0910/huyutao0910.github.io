# 📝 Selected Publications

For my full publication list, please go to my [Google Scholar profile](https://scholar.google.com.hk/citations?user=4sXuGXAAAAAJ&hl=en).

{% raw %}
<div class="hu-pubs" markdown="0">
  <!-- 如果以后要增加论文，复制下面整个 article 区块即可。 -->
  <article class="pub">
    <div class="pub-preview">
      <span class="pub-venue">ICML</span>
      <img loading="lazy" width="1000" height="348" src="/images/hu-pubs/anymod.png" alt="AMNet architecture for low-light video enhancement with optional event and infrared data">
    </div>
    <div class="pub-info">
      <p class="pub-title">
        <a href="https://proceedings.mlr.press/v306/liang26k.html" target="_blank" rel="noopener">AnyMod-LLVE: Low-Light Video Enhancement with Modality-Agnostic Inference</a>
      </p>
      <p>Hangfeng Liang, <strong class="pub-name">Yutao Hu</strong>, Yanhan Hu, Xiaohan Wu, Wenqi Shao, and Ying&nbsp;Fu</p>
      <p><em>Proceedings of the 43rd International Conference on Machine Learning</em>, 2026</p>
      <div class="pub-actions">
        <details>
          <summary title="Show or hide BibTeX">BIB</summary>
          <pre>@inproceedings{pmlr-v306-liang26k,
  title = {{AnyMod-LLVE: Low-Light Video Enhancement with Modality-Agnostic Inference}},
  author = {Liang, Hangfeng and Hu, Yutao and Hu, Yanhan and Wu, Xiaohan and Shao, Wenqi and Fu, Ying},
  booktitle = {Proceedings of the 43rd International Conference on Machine Learning},
  year = {2026},
  series = {Proceedings of Machine Learning Research},
  volume = {306},
  publisher = {PMLR},
  pages = {73241--73257},
  url = {https://proceedings.mlr.press/v306/liang26k.html}
}</pre>
        </details>
        <div class="pub-links">
          <a href="https://arxiv.org/pdf/2606.11186" target="_blank" rel="noopener">PDF</a>
          <a href="https://github.com/lhfgghc/LLVE-AMNet" target="_blank" rel="noopener">CODE</a>
        </div>
      </div>
    </div>
  </article>
</div>

<style>
/* 只设置本栏论文的样式。会议标签颜色和图片宽度可在下方修改。 */
.hu-pubs {
  --venue-blue: #293d98;
  --thumb-width: 160px;
  margin: 1.4em 0 2em;
  padding: 0;
  container: hu-list / inline-size;
  --btn-width: 60px;
  --btn-gap: 12px;
  color: #141414;
  font: 400 17px/1.5 "Helvetica Neue", Arial, sans-serif;
  background: white;
  text-align: left;
}
.hu-pubs *, .hu-pubs *::before, .hu-pubs *::after { box-sizing: border-box; }
.hu-pubs .pub {
  display: grid;
  float: none; width: 100%; min-width: 0; border: none;
  grid-template-columns: var(--thumb-width) minmax(0, 1fr);
  gap: 0 30px;
  align-items: start;
  margin: 0;
  padding: 0;
}
.hu-pubs .pub + .pub { margin-top: 34px; }
.hu-pubs .pub-preview { padding-top: 4px; }
.hu-pubs .pub-venue, .hu-pubs .pub-preview img {
  display: block;
  width: 100%;
  border-radius: 5px;
  box-shadow: 0 3px 9px rgba(0,0,0,.19);
}
.hu-pubs .pub-venue {
  background: var(--venue-blue);
  font: bold 14px/24px Arial, sans-serif;
  color: white;
  text-align: center;
}
.hu-pubs .pub-preview img { height: auto; margin: 10px 0 0; border: none; padding: 0; background: white; }
.hu-pubs .pub-info { min-width: 0; overflow-wrap: anywhere; text-wrap: pretty; }
.hu-pubs .pub-info p { margin: 0; padding: 0; font: inherit; color: inherit; }
.hu-pubs .pub-info .pub-title { font-weight: 500; font-size: 1.05em; color: #080808; }
.hu-pubs .pub-name { font-weight: 600; text-decoration: underline; text-underline-offset: .2em; text-decoration-thickness: 1px; white-space: nowrap; }
.hu-pubs .pub-actions { position: relative; margin-top: 9px; font: 12px/1.25 Arial, sans-serif; }
.hu-pubs .pub-actions details { margin: 0; padding: 0; border: 0; }
.hu-pubs .pub-actions summary, .hu-pubs .pub-actions a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  height: 32px;
  width: var(--btn-width);
  padding: 0;
  color: #121212;
  border: 1.35px solid currentColor;
  background: white;
  border-radius: 3px;
  text-decoration: none;
  font: inherit;
  cursor: pointer;
  list-style: none;
  margin: 0; box-shadow: none; text-shadow: none;
}
.hu-pubs .pub-actions summary::-webkit-details-marker { display: none; }
.hu-pubs .pub-links {
  display: flex;
  gap: var(--btn-gap);
  position: absolute;
  top: 0;
  left: calc(var(--btn-width) + var(--btn-gap));
}
.hu-pubs .pub-actions a:last-child { width: calc(var(--btn-width) + 10px); }
.hu-pubs .pub-actions :is(a,summary):hover, .hu-pubs .pub-actions details[open] > summary {
  background: var(--venue-blue);
  border-color: var(--venue-blue);
  color: white;
}
.hu-pubs :focus-visible { outline: 3px solid #526ad3; outline-offset: 4px; }
.hu-pubs .pub-actions pre {
  white-space: pre-wrap;
  max-width: 100%; line-height: 1.5; overflow-x: auto;
  overflow-wrap: anywhere;
  padding: 14px;
  margin: 12px 0 0;
  border-left: 3px solid var(--venue-blue);
  background: #f4f6fb;
  color: #172349;
  font: 13px/1.5 Consolas, monospace;
  user-select: all;
}
@media (max-width: 760px) {
  .hu-pubs { --thumb-width: 132px; font-size: 16px; }
  .hu-pubs .pub { column-gap: 22px; }
  .hu-pubs .pub-actions :is(a,summary) { height: 38px; }
}
@media (max-width: 545px) {
  .hu-pubs .pub { grid-template-columns: minmax(0, 1fr); row-gap: 14px; }
  .hu-pubs .pub-preview { width: min(185px, 70%); padding-top: 0; }
  .hu-pubs .pub + .pub { margin-top: 34px; }
  .hu-pubs .pub-info .pub-title { font-weight: 600; line-height: 1.35; margin-bottom: 5px; }
  .hu-pubs .pub-actions { margin-top: 12px; }
}
@media (max-width: 300px) {
  .hu-pubs { --btn-width: 48px; --btn-gap: 6px; }
}
.hu-pubs .pub-actions summary::after, .hu-pubs .pub-actions a::after { content: none; }
@container hu-list (max-width: 620px) {
  .hu-pubs .pub { column-gap: 20px; grid-template-columns: 130px minmax(0, 1fr); font-size: 16px; }
}
@container hu-list (max-width: 505px) {
  .hu-pubs .pub { grid-template-columns: minmax(0,1fr); row-gap: 14px; }
  .hu-pubs .pub-preview { width: min(185px, 70%); }
  .hu-pubs .pub-info .pub-title { line-height: 1.4; margin-bottom: 5px; font-weight: 600; }
}
@container hu-list (max-width: 235px) {
  .hu-pubs .pub-actions { --btn-width: 45px; --btn-gap: 5px; }
}
.hu-pubs .pub-title a { color: inherit; text-decoration: none; border: 0; box-shadow: none; }
.hu-pubs .pub-title a:hover { color: var(--venue-blue); text-decoration: underline; }
.hu-pubs .pub-title a::after { content: none; }
</style>
{% endraw %}


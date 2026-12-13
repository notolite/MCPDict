<h2>版本說明: notolite/MCPDict</h2>
<p>This fork added Zyeŋió option to Middle Chinese.</p>
<p>For Zyeŋió, see <a href="https://github.com/kytlogia/Zyevio/">kytlogia: Zyevio</a></p>

<h2>版本說明: colescu/MCPDict</h2>

<p>　　本版本爲苦芋頭基於原作者 Maigo 於 2016 年更新的最後版本所做的微調，修改內容如下：</p>

<ul>
  <li>音韻地位中的韻母現以平聲賅括上、去兩聲，例如「東董送」均記作「東」，再於末尾標明聲調，例如原先的「心通送一開」現顯示爲「心通東一開去」。入聲韻於此基礎上再以小字顯示對應的平聲韻，例如「屋<sub style="font-size: 75%; vertical-align: -0.15em;">東</sub>」。
  <li>刪去了平水韻信息（如「去聲1送」），改爲廣韻反切上下字（如「蘇弄切」）。
  <li>原 APP 使用的中古漢語拼音爲 Polyhedron 的拼音系統，現已過時，不建議初學者使用。本版本新增支持以下兩種拼音，可在設置中選擇：
    <ul>
      <li>切韻拼音：見<a href=https://phesoca.com/tupa/>此文</a>。
      <li>白一平轉寫：見 W. H. Baxter &amp; L. Sagart, <i>Old Chinese: A New Reconstruction</i>, Oxford University Press, 2014.
    </ul>
    少數小韻存在轉換錯誤，例如「爸」字上聲讀法原 APP 分析爲戈韻，實際應爲歌韻。這種情況仍保留原先的音韻地位分析，且爲避免拼音與音韻地位不一致，拼音退回至 Polyhedron 拼音，並以方括號標出，例如「爸」顯示爲「[buax] (並果戈一合上)」。不過這種情況涉及的常用字極少。轉換錯誤的小韻見 <a href=mc_syllable_info_exceptions.tsv><code>mc_syllable_info_exceptions.tsv</code></a>。
</ul>

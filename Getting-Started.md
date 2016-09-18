####Usage####
Right-click with any file and select "Format XAML" to format your XAML source code.

![Context Menu](http://i.imgur.com/gCcNuIS.png)

####Special Characters####
Special characters (e.g., &) are preserved.

####Whitespace####
"Significant whitespace" is respected. In other words, to prevent the rendering of unexpected spaces, newlines will not be added to <Run /> if it is immediately followed by another element.

<table>
<tbody>
<tr>
<th width="350">Significant Whitespace between &lt;Run/&gt;<br>
</th>
<th>&nbsp;</th>
<th width="350">No Whitespace between &lt;Run/&gt;</th>
</tr>
<tr>
<td><img src="http://xamlstyler.codeplex.com/download?DownloadId=156790" alt="" width="125" height="72"></td>
<td>vs</td>
<td><img src="http://xamlstyler.codeplex.com/download?DownloadId=156789" alt="" width="84" height="78"></td>
</tr>
<tr>
<td>
<div>
<pre><span>&lt;</span><span>TextBlock</span><span>&gt;</span><br>  <span>&lt;</span><span>Run</span><span>&gt;</span>A<span>&lt;/</span><span>Run</span><span>&gt;</span><br>  <span>&lt;</span><span>Run</span><span>&gt;</span>B<span>&lt;/</span><span>Run</span><span>&gt;</span><br><span>&lt;/</span><span>TextBlock</span><span>&gt;</span><br></pre>
</div>
</td>
<td>&nbsp;vs</td>
<td>
<div>
<pre><span>&lt;</span><span>TextBlock</span><span>&gt;</span><br>  <span>&lt;</span><span>Run</span><span>&gt;</span>A<span>&lt;/</span><span>Run</span><span>&gt;</span><span>&lt;</span><span>Run</span><span>&gt;</span>B<span>&lt;/</span><span>Run</span><span>&gt;</span><br><span>&lt;/</span><span>TextBlock</span><span>&gt;</span><br></pre>
</div>
</td>
</tr>
</tbody>
</table>

####Indentation####
XAML Styler respects Visual Studio's indentation settings. You can change these options at **Tools → Options → Text Editor → XAML → Tabs**.

![Visual Studio Tab Settings](http://imgur.com/eed0V0C.png)

####Import/Export Settings####
XAML Styler intergrates with Visual Studio's *Import and Export Settings Wizzard*.

![Visual Studio Import/Export Settings](http://imgur.com/ZLC7cYX.png)
# mesheryctl-design-deploy

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

# mesheryctl design deploy

Deploy design

## Synopsis

Command will trigger deploy of design.

The --source-type (-s) flag is deprecated and accepted only for backward compatibility:
its value is ignored and the source type is detected automatically. It will be removed in
a future release.


<pre class='codeblock-pre'>
<div class='codeblock'>
<div class='clipboardjs'>
mesheryctl design deploy [flags]

</div>
</div>
</pre> 

## Examples

Deploy design by providing file path
<pre class='codeblock-pre'>
<div class='codeblock'>
<div class='clipboardjs'>
mesheryctl design deploy -f [filepath]

</div>
</div>
</pre> 

Deploy a saved design by name
<pre class='codeblock-pre'>
<div class='codeblock'>
<div class='clipboardjs'>
mesheryctl design deploy [design-name]

</div>
</div>
</pre> 

## Options

<pre class='codeblock-pre'>
<div class='codeblock'>
  -f, --file string   Path to design file
  -h, --help          help for deploy
      --skip-save     Skip saving a design

</div>
</pre>

## Options inherited from parent commands

<pre class='codeblock-pre'>
<div class='codeblock'>
      --config string   path to config file (default "~/.meshery/config.yaml")
  -t, --token string    Path to token file default from current context
  -v, --verbose         verbose output

</div>
</pre>

## Screenshots

Usage of mesheryctl design deploy
![pattern-onboard-usage](../../../images/app-onboard.png)

## See Also

Go back to [command reference index](/docs-preview/pr-preview/pr-1/reference/mesheryctl/), if you want to add content manually to the CLI documentation, please refer to the [instruction](/docs-preview/pr-preview/pr-1/project/contributing/cli/cli/#documenting) for guidance.

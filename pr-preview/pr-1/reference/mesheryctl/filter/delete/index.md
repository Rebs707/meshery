# mesheryctl-filter-delete

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

# mesheryctl filter delete

Delete a filter file

## Synopsis

Delete a filter file using the name or ID of a filter.
	
<pre class='codeblock-pre'>
<div class='codeblock'>
<div class='clipboardjs'>
mesheryctl filter delete [filter-name | ID] [flags]

</div>
</div>
</pre> 

## Examples

Delete the specified WASM filter file using name or ID
A unique prefix of the name or ID can also be provided. ID prefixes are resolved first; if none matches, names are resolved, where an exact name wins over longer names that share the prefix.
If the name or prefix matches more than one filter, the command reports the ambiguity and deletes nothing.
<pre class='codeblock-pre'>
<div class='codeblock'>
<div class='clipboardjs'>
mesheryctl filter delete [filter-name | ID]

</div>
</div>
</pre> 

## Options

<pre class='codeblock-pre'>
<div class='codeblock'>
  -h, --help   help for delete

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

## See Also

Go back to [command reference index](/docs-preview/pr-preview/pr-1/reference/mesheryctl/), if you want to add content manually to the CLI documentation, please refer to the [instruction](/docs-preview/pr-preview/pr-1/project/contributing/cli/cli/#documenting) for guidance.

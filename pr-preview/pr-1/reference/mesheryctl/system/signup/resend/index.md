# mesheryctl-system-signup-resend

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

# mesheryctl system signup resend

Resend the verification code for a pending sign-up

## Synopsis

Request a new six-digit verification code for a pending sign-up, respecting cooldown and resend limits.
<pre class='codeblock-pre'>
<div class='codeblock'>
<div class='clipboardjs'>
mesheryctl system signup resend [flags]

</div>
</div>
</pre> 

## Examples

Resend the verification code for the only pending sign-up.
<pre class='codeblock-pre'>
<div class='codeblock'>
<div class='clipboardjs'>
mesheryctl system signup resend -o json

</div>
</div>
</pre> 

Resend the verification code for a specific sign-up ID.
<pre class='codeblock-pre'>
<div class='codeblock'>
<div class='clipboardjs'>
mesheryctl system signup resend --signup-id 00000000-0000-0000-0000-000000000000 -o json

</div>
</div>
</pre> 

## Options

<pre class='codeblock-pre'>
<div class='codeblock'>
  -h, --help                   help for resend
  -o, --output-format string   output format (json)
      --signup-id string       sign-up ID returned by 'system signup start' (optional when only one sign-up is pending)

</div>
</pre>

## Options inherited from parent commands

<pre class='codeblock-pre'>
<div class='codeblock'>
      --config string    path to config file (default "~/.meshery/config.yaml")
  -c, --context string   (optional) temporarily change the current context.
  -v, --verbose          verbose output
  -y, --yes              (optional) assume yes for user interactive prompts.

</div>
</pre>

## See Also

Go back to [command reference index](/docs-preview/pr-preview/pr-1/reference/mesheryctl/), if you want to add content manually to the CLI documentation, please refer to the [instruction](/docs-preview/pr-preview/pr-1/project/contributing/cli/cli/#documenting) for guidance.

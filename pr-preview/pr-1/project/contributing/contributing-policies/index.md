# Contributing to Meshery Policies

> How to contribute to Meshery Policies

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

## Background
Meshery evaluates the relationships in a design with a built-in policy engine, written in Go. The engine's [policies](/docs-preview/pr-preview/pr-1/concepts/logical/policies/) decide which relationships to create, update or delete, and which component configuration to patch.

## Prerequisites
To contribute to the policy engine, you need [Go](https://go.dev/doc/install) and a clone of the [Meshery](https://github.com/meshery/meshery/) repository.

## Components of Meshery Policy Engine

The engine and its policies are in [`server/policies`](https://github.com/meshery/meshery/tree/master/server/policies):

- `engine.go` runs the evaluation: it validates existing relationships, identifies new ones, and applies their side effects.
- `policy.go` defines the `RelationshipPolicy` interface that every policy implements.
- Each `policy_<name>.go` file contains one policy, such as `policy_binding.go` or `policy_hierarchical.go`.
- `doc.go` describes the evaluation pipeline, the determinism rules, and the steps for adding a policy.

Policies contain the evaluation logic. The relationships themselves are JSON definitions in each model's `relationships` directory. To add or change one of those, see [Contributing to Relationships](/docs-preview/pr-preview/pr-1/project/contributing/models/relationships/).

Meshery Server runs the engine when a client calls the [evaluation endpoint](/docs-preview/pr-preview/pr-1/reference/rest-apis/) with a design. Each evaluation reads the registered relationships from the registry, so a newly imported relationship applies without a server restart. The same code is also built as a WebAssembly module for the browser, with:



<pre class="codeblock-pre">
	<span class="codeblock">
		<code class="clipboardjs">make policy-engine</code>
	</span>
</pre>


## Testing the Policy Engine

A design can contain many different relationships, so a change to one policy can affect others. If you are fixing a bug, get the design from the issue or from the person who reported it, and add a test that reproduces the problem.

Run the engine's tests with:



<pre class="codeblock-pre">
	<span class="codeblock">
		<code class="clipboardjs">make policy-test</code>
	</span>
</pre>

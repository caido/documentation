---
description: "A step-by-step guide to building a YAML configuration file or SDK script that deploys a new Caido instance from an existing one."
---

# Building a Startup Script

You can copy the setup of an existing Caido instance into a YAML configuration file or an SDK script. Use that file to launch new instances with the same project, scopes, and plugins.

Workflows and environment variables are applied after the instance starts, with an SDK script.

<ProContainer>
Automatic registration with a registration key is available for Teams.
</ProContainer>

## Create a Registration Key

A new instance must be claimed before anyone can log in. For unattended deployments, create a [registration key](/dashboard/guides/create_registration_key) in the Caido Dashboard.

1. Open the [Caido Dashboard](https://dashboard.caido.io).
2. Select your Team workspace.
3. Open **Registration Keys**.
4. Click **Create Key**.
5. Set a description, prefix, and expiration. Enable **Reusable** if the key will claim more than one instance.

Copy the key. Registration keys start with `ckey_`.

For the full form fields, see [Creating a Registration Key](/dashboard/guides/create_registration_key).

## Collect Settings from the Current Instance

Open the instance you want to copy and note these values:

- The project name in `Workspace`.
- Scope preset names, `In Scope` targets, and `Out of Scope` targets.
- Installed plugin store identifiers, such as `scanner`.
- Workflow definitions, if the new instance needs the same workflows.
- Environment names and variables, if the new instance needs the same environments.

The store identifier is the plugin manifest ID. Official plugins use a short name such as `scanner`. For community plugins, use the `id` field in the plugin `manifest.json` file.

::: info
The configuration file can set the project name, scopes, plugins, and registration key. Workflows and environment variables are applied with the SDK after the instance starts.
:::

## Write a YAML Configuration File

Create a file named `caido.yaml`. Set `version` to the Caido version you will launch. Replace the example values with the settings from your instance.

```yaml
version: "0.60.1"

config:
  cloud:
    registration_key: "ckey_xxxxx"

  project:
    name: "Assessment"
    scopes:
      - name: "Example Scope"
        allowlist:
          - "*.example.com"
        denylist:
          - "admin.example.com"

  plugins:
    - store: "scanner"

  runtime:
    open_browser: false
```

Launch the instance with the file:

```bash
caido-cli --config /path/to/caido.yaml
```

When the instance starts, it registers with the key and creates the project, scopes, and plugins from the file.

For every configuration option, see [Configuration File](/app/guides/config).

::: warning
Do not commit registration keys, Personal Access Tokens, or secret environment variable values to source control.
:::

## Apply Workflows and Environment Variables with the SDK

If the new instance also needs workflows or environment variables, create a [Personal Access Token](/dashboard/guides/create_pat) and run an SDK script after the instance is registered.

You can also use the SDK as the only setup path. In that case, launch the instance with the registration key, then let the script create the project, scopes, and plugins as well.

### Read Workflows from the Current Instance

Connect to the instance you want to copy and list its workflows. Each workflow includes a `definition` object, a `global` scope flag, and an `enabled` flag. Pass those values to the new instance so the copy keeps the same scope and enabled state.

```typescript
import { Client } from "@caido/sdk-client";

async function main() {
  const client = new Client({
    url: process.env["CAIDO_INSTANCE_URL"] ?? "http://localhost:8080",
    auth: {
      pat: process.env["CAIDO_PAT"]!,
    },
  });

  await client.connect();

  const workflows = await client.workflow.list();
  for (const workflow of workflows) {
    if (workflow.readOnly) {
      continue;
    }

    console.log(
      JSON.stringify(
        {
          name: workflow.name,
          global: workflow.global,
          enabled: workflow.enabled,
          definition: workflow.definition,
        },
        null,
        2,
      ),
    );
  }
}

main().catch((error: unknown) => {
  console.error(error);
  process.exit(1);
});
```

Skip read-only workflows. Those belong to installed plugins and are restored when the plugin is installed.

### Configure the New Instance

Install `@caido/sdk-client` in a Node.js project:

```bash
pnpm add @caido/sdk-client
```

Set the instance URL and PAT:

```bash
export CAIDO_INSTANCE_URL=http://127.0.0.1:8080
export CAIDO_PAT=caido_xxxxx
```

Create `configure.ts`. Replace the example project, scopes, plugins, workflows, and environment variables with the values from your instance.

```typescript
import { Client } from "@caido/sdk-client";

async function main() {
  const instanceUrl =
    process.env["CAIDO_INSTANCE_URL"] ?? "http://127.0.0.1:8080";
  const pat = process.env["CAIDO_PAT"];

  if (pat === undefined || pat === "") {
    console.error("CAIDO_PAT environment variable is required");
    process.exit(1);
  }

  const client = new Client({
    url: instanceUrl,
    auth: {
      pat: pat,
      cache: {
        file: ".caido-token.json",
      },
    },
  });

  await client.connect();

  const projects = await client.project.list();
  let project = projects.find((item) => item.name === "Assessment");

  if (project === undefined) {
    project = await client.project.create({
      name: "Assessment",
      temporary: false,
    });
    console.log("Created project:", project.name);
  } else {
    console.log("Project already exists:", project.name);
  }

  await client.project.select(project.id);
  console.log("Selected project:", project.name);

  const scopes = await client.scope.list();
  if (!scopes.some((scope) => scope.name === "Example Scope")) {
    await client.scope.create({
      name: "Example Scope",
      allowlist: ["*.example.com"],
      denylist: ["admin.example.com"],
    });
    console.log("Created scope: Example Scope");
  } else {
    console.log("Scope already exists: Example Scope");
  }

  const scanner = await client.plugin.pluginPackage("scanner");
  if (scanner === undefined) {
    await client.plugin.install({ manifestId: "scanner" });
    console.log("Installed plugin: scanner");
  } else {
    console.log("Plugin already installed: scanner");
  }

  // Minimal Convert workflow (Base64 Decode) for testing.
  // Replace with output from the read script when copying your own.
  const workflowCopy = {
    global: true,
    enabled: true,
    definition: {
      edition: 2,
      id: "01950000-0000-7000-8000-000000000001",
      kind: "convert",
      name: "Test Base64 Decode",
      description: "Sample workflow created by configure.ts",
      graph: {
        nodes: [
          {
            id: 0,
            alias: "convert_start",
            definition_id: "caido/convert-start",
            display: { x: 0, y: 0 },
            inputs: [],
            name: "Convert Start",
            version: "0.1.0",
          },
          {
            id: 1,
            alias: "base64_decode",
            definition_id: "caido/base64-decode",
            display: { x: 0, y: 150 },
            inputs: [
              {
                alias: "data",
                value: {
                  data: "$convert_start.data",
                  kind: "ref",
                },
              },
            ],
            name: "Base64 Decode",
            version: "0.1.0",
          },
          {
            id: 2,
            alias: "convert_end",
            definition_id: "caido/convert-end",
            display: { x: 0, y: 300 },
            inputs: [
              {
                alias: "data",
                value: {
                  data: "$base64_decode.data",
                  kind: "ref",
                },
              },
            ],
            name: "Convert End",
            version: "0.1.0",
          },
        ],
        edges: [
          {
            source: { exec_alias: "exec", node_id: 0 },
            target: { exec_alias: "exec", node_id: 1 },
          },
          {
            source: { exec_alias: "exec", node_id: 1 },
            target: { exec_alias: "exec", node_id: 2 },
          },
        ],
      },
    } as Record<string, unknown>,
  };

  if (Object.keys(workflowCopy.definition).length > 0) {
    const workflowName =
      typeof workflowCopy.definition["name"] === "string"
        ? workflowCopy.definition["name"]
        : undefined;
    const existingWorkflows = await client.workflow.list();
    const alreadyExists =
      workflowName !== undefined &&
      existingWorkflows.some((workflow) => workflow.name === workflowName);

    if (!alreadyExists) {
      const created = await client.workflow.create({
        definition: workflowCopy.definition,
        global: workflowCopy.global,
      });
      if (created.enabled !== workflowCopy.enabled) {
        await client.workflow.toggle(created.id, workflowCopy.enabled);
      }
      console.log("Created workflow:", created.name);
    } else {
      console.log("Workflow already exists:", workflowName);
    }
  } else {
    console.log("Skipped workflow creation: workflow definition is empty");
  }

  const environments = await client.environment.list();
  let environment = environments.find((item) => item.name === "Production");
  if (environment === undefined) {
    environment = await client.environment.create({
      name: "Production",
      variables: [
        {
          name: "API_BASE_URL",
          value: "https://api.example.com",
          kind: "PLAIN",
        },
      ],
    });
    console.log("Created environment:", environment.name);
  } else {
    console.log("Environment already exists:", environment.name);
  }

  await client.environment.select(environment.id);
  console.log("Selected environment:", environment.name);
}

main().catch((error: unknown) => {
  console.error(error);
  process.exit(1);
});
```

Run the script:

```bash
node configure.ts
```

Modern versions of Node.js can run TypeScript directly. If the script fails to start, update Node.js.

If you launched the instance with the YAML file, the project, scopes, and plugins already exist. The script selects that project, then adds workflows and environment variables.

For a longer SDK walkthrough, see [Orchestrating Caido Headless](/app/tutorials/headless_orchestration).

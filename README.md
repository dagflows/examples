# Dagflows Examples

These examples build one small order pipeline, a step at a time. Step 1 is a single node that
returns five orders. By step 8 the pipeline runs six nodes across Python, Go and TypeScript, starts
when a webhook delivers the orders, and signs its report with a secret key.

Each step adds one idea to the step before it, so start at step 1.

| Step | What it adds | Languages |
|---|---|---|
| 1. [Your first node](01-first-node) | A workflow with one node, run by hand | Python, Go or Node |
| 2. [Typed node](02-typed-node) | The node's output declared as a type | Python, Go or TypeScript |
| 3. [Several nodes](03-several-nodes) | A chain of nodes, each fed its parent's output | Python, Go or TypeScript |
| 4. [Two languages](04-two-languages) | One workflow across a Python and a Go project | Python and Go |
| 5. [Fan-out and join](05-fan-out-and-join) | Two branches that run side by side and meet in one node | Python, Go and TypeScript |
| 6. [Trigger](06-trigger) | The orders arrive as a typed event that starts the run | Python, Go and TypeScript |
| 7. [Webhook](07-webhook) | The same trigger, started by a signed request from outside | Python, Go and TypeScript |
| 8. [Variables and secrets](08-variables-and-secrets) | Values and a key kept on Dagflows instead of in the code | Python, Go and TypeScript |

## A Few Words First

- A **workflow** is your code: a set of **nodes**, functions that Dagflows runs for you in order.
- A node's **output** is what it returns. Dagflows hands it to the nodes that depend on it.
- To **deploy** is to have Dagflows build the code into a **version** of the workflow.
- A **run** is one execution of that version. Each node of a run has its own status, logs and
  output.

## Deploy an Example on Dagflows

Every example deploys the same way, straight from this repository. All you need is a Dagflows
account.

### 1. Sign Up

Create an account at [app.dagflows.com](https://app.dagflows.com) and verify your email. Your
account comes with an organization, where your projects live.

### 2. Pick the Example's Folder

Each example is a folder of this repository, and a workflow builds from the folder you name as its
**root directory**:

- Steps 1 to 3 have a folder per language, each a whole workflow on its own. Name the one you
  want, such as `01-first-node/python`, `01-first-node/go` or `01-first-node/node`.
- From step 4 on, the step's folder holds all of its projects and a `dagflows.yaml` that makes
  them one workflow. Name the step's folder, such as `04-two-languages`.

### 3. Create a Project

In the sidebar, open **Projects** and click **New project**. Name it, for example `Examples`.

![The Create project dialog](images/new-project.png)

### 4. Create the Workflow

In the project, click **New workflow** and name it `order-pipeline`. If the dialog lists your GitHub
repositories, click **Enter a URL instead**. Give the **Git URL**
`https://github.com/dagflows/examples` and the **Git branch** `main`. A **Root directory** field
appears once the URL is in: enter the example's folder, such as `01-first-node/python`, and click
**Create**.

![The Create workflow dialog with the examples' URL, the branch and the root directory](images/new-workflow.png)

### 5. Deploy It

On the workflow's page, click **Deploy**. Set **Reference type** to **Tag**, enter `v1.0.0` in
**Tag**, and click **Deploy**.

![The Deploy workflow dialog with the tag](images/deploy.png)

The examples are released as tags, and a release is never changed. A deploy of `v1.0.0` builds
the same code every time, whatever changes in this repository later.

The **Builds** tab follows the build while Dagflows clones the repository, installs what each
project needs and builds the nodes. Once it finishes, that build is the version that runs. If it
fails, its log says why.

![A finished build on the Builds tab](images/build.png)

### 6. Run It

On the **Runs** tab, click **Run**. Steps 1 to 5 take no payload, so leave the box empty and click
**Run**. Steps 6 to 8 say what to send.

![The Run workflow dialog](images/run.png)

Open the run to follow it: each node, its status, its logs and its output.

![A finished run with its node, its log and its output](images/run-detail.png)

### Moving On to the Next Step

Keep the same workflow for every step. On its **Settings** tab, under **General**, change **Root
directory** to the next step's folder, such as `02-typed-node/python`, and click **Save changes**.
Then click **Deploy** and deploy the same tag, `v1.0.0`.

This way the whole series fits the Free plan, which holds two workflows.

### Your Own Copy

To change an example's code, or to have each push deploy it, copy its folder into a repository of
your own. Create an empty repository on GitHub, then:

```bash
git clone https://github.com/dagflows/examples.git
mkdir my-workflow
cp -r examples/01-first-node/python/. my-workflow/
cd my-workflow
git init -b main
git add .
git commit -m "Step 1"
git remote add origin https://github.com/YOUR-NAME/my-workflow.git
git push -u origin main
```

Create the workflow from your repository and leave **Root directory** empty, since the example's
files are now at the repository's root. To deploy it, click **Deploy** and leave **Commit hash**
empty, which builds the newest commit of the branch. A public repository builds as it is. To build
a private one, or to deploy each push, connect GitHub first, in
**Settings → Connected accounts → Connect GitHub**.

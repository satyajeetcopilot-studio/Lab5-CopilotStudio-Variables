# Lab 5: Variables

Give a Microsoft Copilot Studio agent a memory: capture what the user says, store it in variables, and reuse it in replies and in other topics.

**Slides:** [Variables.pptx](Variables.pptx)

The agent itself lives in Copilot Studio and is not included in this folder.

## What you will build

```mermaid
flowchart TD
    T["<b>Trigger</b><br/>I need help with my order"] --> Q1["<b>Question</b><br/>What is your name?"]
    Q1 -->|saves Global.CustomerName| Q2["<b>Question</b><br/>What is your order number?"]
    Q2 -->|saves Topic.OrderId| C{"OrderId greater than 0?"}
    C -->|Yes| M["<b>Message</b><br/>Thanks CustomerName, checking OrderId"]
```

| Variable | Scope | Type | Why this scope |
| --- | --- | --- | --- |
| `Global.CustomerName` | Global | String | Other topics greet the user by name |
| `Topic.OrderId` | Topic | Number | Only this topic needs it |

## Prerequisites

- Access to [Copilot Studio](https://copilotstudio.microsoft.com), with an agent you can edit
- About 20 minutes

## Build it

1. **Create a topic.** Go to **Topics > Add a topic > From blank** and add the trigger `I need help with my order`.
2. **Ask for the name.** Add a **Question** node: `What is your name?` Set **Identify** to **Person name** and save the answer as `CustomerName`.
3. **Make it global.** In **Variable properties**, select **Global (any topic can access)**.
4. **Ask for the order number.** Add a **Question** node: `What is your order number?` Set **Identify** to **Number** and save the answer as `OrderId`.
5. **Check the number.** Add a **Condition** node: `OrderId` is greater than `0`.
6. **Reply with both values.** Under the condition, add a **Message** node. Use **{x}** to insert each variable: `Thanks {CustomerName}, checking {OrderId}`.
7. **Add a second topic.** Create another topic whose message uses `Global.CustomerName`, for example `Welcome back, {CustomerName}!`
8. **Save.**

## Test it

Open the test pane and the **Variables** panel, then try:

| Speaker | Message |
| --- | --- |
| You | I need help with my order |
| Agent | What is your name? |
| You | Asha Rao |
| Agent | What is your order number? |
| You | 4521 |
| Agent | Thanks Asha Rao, checking 4521 |

You are done when:

- [ ] The reply shows the name and order number.
- [ ] The second topic greets the user by name.
- [ ] **Start over** clears both values.

**Extra challenge:** add a question that captures an email address using the **Email** entity.

## Which scope should I use?

Work down the table and stop at the first match.

| The value is needed | Use | Example |
| --- | --- | --- |
| Only inside this topic | Topic variable (default) | `Topic.IssueType` |
| By one topic you redirect to | Topic input and output, passed on the **Redirect** node | |
| Across the whole conversation | Global variable | `Global.CustomerName` |
| With a different value in dev, test and production | Environment variable, read-only in Copilot Studio | Support API address |

Copilot Studio also supplies ready-made **System** variables, such as `System.User.Email`.

## Good to know

- **The first value sets the type.** A Number variable will not accept text later.
- **Use String for phone numbers.** Leading zeros matter, and you never do maths with them.
- **Handle Blank.** Check for an empty value before using a variable.
- **Global values last until the session ends.** To clear them sooner, use a **Clear variable values** node or **Start over**.
- **Never store secrets as plain text.** Use environment variables backed by Key Vault.

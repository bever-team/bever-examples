# Expense claims

Employees file expense claims; Finance approves, rejects, and pays them.

- `Field Status State(Draft, Submitted, Approved, Rejected, Paid) = Draft`: every claim starts as a draft, and no edit can change its status.
- Named transitions (`Action Submit Claim` with `Transition Status Draft, Rejected -> Submitted`), each with its own `By` rules: the employee submits, Finance approves, rejects, and pays.
- A rejected claim goes back to the employee, who can submit it again.
- `Present` overrides for transitions: a primary Submit button and a confirmation before rejecting.

## Try it

Register two accounts and make the second one Finance (`bever identity role add --email <email> --role Finance`). As the first, create a claim and submit it: the Submit button disappears, because the claim is no longer a draft. Sign in as Finance to approve or reject it; the employee is never offered Approve, and the API refuses it.

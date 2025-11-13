# BitCurate

**BitCurate** is a decentralized, trustless content curation protocol built on the **Stacks Layer 2**, leveraging **Bitcoin's security** to enable transparent, community-driven evaluation of online content. Participants can contribute, appraise, reward, and flag content while building reputation in a censorship-resistant system.

---

## 🔗 Key Features

* **Trustless Content Submission** – Submit links with metadata and pay a fee to discourage spam.
* **Reputation-Weighted Voting** – Upvote or downvote with influence based on earned credibility.
* **Incentive Model** – Reward creators with STX tokens for high-quality contributions.
* **Flagging System** – Report inappropriate content; administrator moderation supported.
* **Protocol Governance** – Dynamic management of topics, fees, and content moderation by a protocol administrator.

---

## 🚀 Technology Stack

* **Language**: Clarity Smart Contracts
* **Blockchain Layer**: Stacks Layer 2
* **Settlement Layer**: Bitcoin
* **Token**: STX (Stacks Token)

---

## 🧠 Protocol Architecture

```text
                          +------------------------+
                          |    End Users (UI/App)  |
                          +------------------------+
                                     |
                  ---------------------------------------------
                  |                    |                      |
         [Submit Item]         [Appraise Item]         [Reward Creator]
                  |                    |                      |
                  v                    v                      v
         +-----------------------------------------------------------+
         |                    BitCurate Smart Contract               |
         +-----------------------------------------------------------+
         | - contribute-item                                         |
         | - appraise-item                                           |
         | - reward-originator                                       |
         | - flag-item                                               |
         | - retrieve-top-items                                      |
         | - adjust-submission-charge (admin)                        |
         | - expunge-item (admin)                                    |
         | - introduce-topic (admin)                                 |
         +-----------------------------------------------------------+
                  |                    |                      |
    +--------------------+  +--------------------+  +--------------------+
    | curated-items Map  |  | participant-credibility |  | participant-appraisals |
    +--------------------+  +--------------------+  +--------------------+
                                     |
                         +---------------------------+
                         | Bitcoin via Stacks L2 STX |
                         +---------------------------+
```

---

## 🧩 Smart Contract Components

### Constants

* **PROTOCOL\_ADMINISTRATOR**: Owner authority.
* **Error Codes**: Ranged from `u100` to `u109` for validation and state checks.
* **Submission Charge**: Configurable STX fee per submission.

### Data Maps

* `curated-items`: Stores metadata of contributed content.
* `participant-appraisals`: Tracks votes (up/down) by users.
* `participant-credibility`: Stores user reputation scores.

### Key Functions

#### Public

* `contribute-item(headline, hyperlink, topic)`: Submit new content.
* `appraise-item(id, appraisal)`: Upvote/downvote.
* `reward-originator(id, amount)`: Send STX reward.
* `flag-item(id)`: Report problematic content.
* `adjust-submission-charge(new-fee)`: Admin-only fee change.
* `expunge-item(id)`: Admin-only deletion.
* `introduce-topic(new-topic)`: Add content category.

#### Read-Only

* `retrieve-item-details(id)`
* `retrieve-participant-appraisal(user, id)`
* `retrieve-aggregate-submissions()`
* `retrieve-participant-credibility(user)`
* `get-item-ids(count)`
* `retrieve-top-items(limit)`

---

## ✅ Incentive & Reputation System

* **Appraisals**: Binary (+1 / -1) votes stored per user.
* **Reputation**: User’s credibility increases with consistent quality participation.
* **Gratuities**: Users voluntarily tip content originators in STX.

---

## 📜 Example Use Cases

* **Community Journalism**: Share and curate local news with economic support.
* **Educational Aggregators**: Surface high-value learning material.
* **Decentralized Review Systems**: Appraise articles, tools, or art.
* **Moderated Communities**: Run trustless forums with signal-to-noise optimization.

---

## 🛡️ Security Considerations

* Reputation manipulation is mitigated by limiting vote weight to real participation.
* Submission spam discouraged by a configurable fee.
* Admin controls are explicit and verifiable on-chain.

---

## 📖 Deployment & Integration

### Requirements

* Clarity-supported environment (e.g. [Clarinet](https://docs.stacks.co/docs/clarity/overview/))
* STX tokens for interaction and gas

### Deployment Steps

1. Compile the contract with Clarinet.
2. Deploy to Stacks testnet/mainnet.
3. Use the provided public functions to interact or build a frontend client.

---

## 📬 Contact & Contribution

If you're interested in contributing or integrating BitCurate:

* Submit issues or pull requests
* Reach out via [Stacks Discord](https://discord.gg/stacks)

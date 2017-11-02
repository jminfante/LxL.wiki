### What is the token model?

**Projects are raising money by creating and then selling their own tokens** through crowdfunding on a blockchain. At first glance this just looks like a new way to raise money, much like how a normal company issues and sells stock to raise capital. At second glance it goes far beyond that. ([Fred Ehrsam, Aug 1, 2016](https://blog.coinbase.com/app-coins-and-the-dawn-of-the-decentralized-business-model-8b8c951e734f))

There are a few key components to these tokens:
- They are the currency that is used in the app itself.
- Contributors to the app are directly paid for their contributions in tokens. This can be extremely granular.
- The tokens are easily converted to any local currency since they are on the blockchain.

This is where the phenomenon goes beyond just a new way of raising money. It is projects creating their own economic ecosystems to make the entire thing tick. More precisely, it **is about an entirely new business model that is being created and tried for the first time: a decentralized business model**. In this model there is no central controlling company, and has shared contributions and ownership by all involved. This business model is uniquely enabled by the combination of the internet and cryptocurrency.


When **considering raising money through a token**, a few common questions arise:
- Should we consider the token model?
- How do we perform the token sale?
- Is this legal?

Should we consider the token model?

In short: if your project has a network effect, yes.

While tokens serve many functions,** the biggest benefit to the token model is that it provides the economic incentives for your network to get off the ground **and overcome the classic chicken and egg problem. In other words, it gives all users of your app the ability to own a little piece of your network, incentivizing them to start using it at the start. This gives it a higher chance of success with a lot less capital needed.

How do we identify the network effect in our project?

It may take a little work to think about what this would look like for your project. My hunch is that a surprising percentage of current and future businesses fall into this category since most businesses rely on some kind of network effect. It’s important to recognize what the network (or networks!) within our project are.

**How do we perform the token sale?**

There have been two major types of fundraising through protocol tokens:

**1. Pre-release sales**

Pre-release sales have historically been most common and can be conducted in fiat, digital currency, or some combination. Examples include Ethereum (pre-sold ether for bitcoin), ZCash (pre-sold ZCash for fiat in a traditional equity fundraise from angel and institutional investors). They occur when a project needs money to develop and test a protocol to get it off the ground. Importantly, this means the protocol’s native token also has not yet been created, so IOUs for those tokens are being sold, not the token itself.

**2. Post-release sales**

Post-release sales are increasingly common. While they can be conducted through a central escrow agent, they are increasingly being conducted through a smart contract on the Ethereum blockchain which accepts crypto and atomically pays out the new protocol token. A recent example is the FirstBlood project. They occur when a project has launched an initial version of their protocol and corresponding token and wants money to continue its development. The project can then use digital currency raised to fund the continued development of the project.

Pre-release sales make sense: it’s hard work to get a well-thought-out and tested protocol off the ground. Just like a startup, funding is often needed to get to an initial release. However, there are problems with these pre-release sales: we’ve gone off the blockchain and there’s now an IOU for a token that doesn’t yet exist. We also now need some kind of legal entity to accept these initial investments (more on that later).

A potential approach to get the early funding benefits of a pre-release sale with the reduced trust required in a post-release sale is as follows:

- Create your protocol token as a standard Ethereum (ERC20) token, but just release to the blockchain the standard functions needed to create the token and have it fit the ERC20 standard. At this point none of the “hard part” of writing the protocol has been done. Said another way, you modularize the development of the protocol such that you just release the standard token functionality (send, receive, basic accounting) on-chain as the first piece of the protocol developed, with the rest to be completed later.

- Use the digital currency raised to fund further development of the protocol.

This approach avoids the trusted/centralized “IOU” portion of pre-sales by giving token purchasers the token itself, even though the protocol is not yet complete. It obviously has its risks: projects funded this way could never come to fruition, like any early project. But the forces in the world from both sides are clear: developers want to be able to raise money to create new protocols and people want access to these new protocol tokens as early as possible. The two will converge and stabilize in a way where developers and future users can fund projects to a minimum viable product more easily.

**How much of the token should we sell and how should we distribute the funds raised?**

Different approaches will make sense for different protocols.

The current norm is setting aside 10–20% of the protocol tokens and selling the remaining 80–90%. A small portion of tokens set aside immediately goes to the core developers of the protocol to recognize their work to date, with the majority set aside to fund future work. This gives the project two sources of funding: the funds raised in the initial sale, and the ability to sell or disburse the tokens held back in the future.

Whether or not these rough allocations make sense remains to be seen. A typical startup has the opposite structure: typically 20% (not 80–90%) of a project is sold in its first funding.

Some combination of three things will happen in the future as a result:

- Protocols will hold back more than 10–20% of the tokens in the initial sale. This allows for more cushion to fund development. In a scenario where these funds are not really needed, token holders could vote to distribute or burn those funds so all token holders get an even share of that value back.

- The companies who have built value-added services on top of these protocols will directly pay for or themselves work on the protocols in the future. We’ve seen some of the major internet companies like Google, Facebook, and Apple do this with current core internet protocols. The Bitcoin Foundation is an early example of this: industry members had paid memberships which funded core developers.

- The users of these protocols could agree on mutual dilution. This is a way of using the protocol to raise funds for further development, much in the way that everyone in a startup will dilute themselves to create more options for new employees. This requires reasonably-functioning decentralized governance. Something similar was proposed by Vitalik when the Ethereum foundation was running low on funds, but became unnecessary as the price of Ethereum climbed. I’m not aware of this being done yet in practice, but I think it will become more common in the future along with the first two points.

**Legal structures used to handle funds raised**

Most groups who have raised funds through a token sale create some kind of entity to handle the funds raised. The most common structure at the moment is setting up an (often Swiss) foundation. This foundation has some governance, much like the corporate governance you’d see in a normal company, which determines both the initial and ongoing distribution of funds raised. This is what Ethereum has done, more or less. Many C corporations in the US are searching for a good structure at the moment.

A simple answer here may ultimately be the best one: don’t create an entity at all. Allow the token holders to vote on the disbursement of the funds raised to develop the protocol in a decentralized governance style.
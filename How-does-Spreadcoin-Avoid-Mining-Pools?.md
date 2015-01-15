This is one of the most recurring questions in all forums. Mr. Spread has ansewered this question several times:

[Quote from: Mr. Spread on September 10, 2014, 03:19:21 AM](https://bitcointalk.org/index.php?topic=715435.msg8754610#msg8754610)
> The general idea is that there is some additional information in each block that proofs that miner knows whole block and private key for spending coinbase transaction. That means that if you mine in a pool you can submit shares as usual and get reward for them but if you will actually find a valid block then you can send it directly to the network instead of the pool and get full reward for it. Pool may detect it and ban you but this is still may be advantageous for you. If your mining power gives you low probability of finding a block then if you will accidentally find a block it gives you more profit even if the pool will ban you for not sharing this block. If you have enough mining power to find blocks consistently then you can connect to a pool and submit shares for some time but steal the first found block, this way you can get both reward for your shares and actual block that you mined, this is like doubling your hashrate.
> Given all this I don't expect that anyone will create a pool. But if someone will then I will modify whatever miner software will be used for it to implement the stealing described above, we may expect that most pool miners will then switch to this cheating version which will make this pool useless.

[Quote from: Mr. Spread on September 11, 2014, 11:35:35 PM](https://bitcointalk.org/index.php?topic=715435.msg8783519#msg8783519)
> _Quote from: girino on September 11, 2014, 11:07:48 PM_
> > AFAIK, it makes no difference to send the new block to the pool or send it directly to the network, since it doesn't matter who posts it, but ratter who is able to retrieve it.
>
> It is important if both miner and pool knows the private key. Whoever will be first to broadcast the spending transaction to other miners will win.

> _Quote from: girino on September 11, 2014, 11:07:48 PM_
> > Since the miner must have the PK to mine, it can always spend the money from the pool, even the blocks he did not mine by himself.
>
> Pool can give different private keys to different miners.

> _Quote from: girino on September 11, 2014, 11:07:48 PM_
> > And if I get that right, to be accepted the block must not only hash to a certain difficulty, but also the generated coins must be sent to the same address that signs the block? So i can't mine directly to more than one address like p2pool does?
>
> Yes.

And a more technical discission can be found on the links below:
* https://bitcointalk.org/index.php?topic=715435.msg9256953#msg9256953
* https://bitcointalk.org/index.php?topic=715435.msg9273182#msg9273182
* https://bitcointalk.org/index.php?topic=715435.msg9282072#msg9282072
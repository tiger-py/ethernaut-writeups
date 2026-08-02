# Level 0 — Hello Ethernaut 📓

*Learning notes. Writing these mostly so future-me remembers how any of this works.*

> **Target:** read a value off the level instance · **Vuln:** sensitive data in a `public` variable · **Real lesson:** on-chain ≠ secret

---

So this is the tutorial level and I went in thinking "okay, warmup, easy." Which it was, but I still managed to get stuck for a bit, so clearly there was something to learn here. Notes below.

## First thing that confused me: two objects

There's `ethernaut` and there's `contract` and they are NOT the same thing. I kept reaching for `contract.owner()` and getting `is not a function`, and then `ethernaut.owner()` worked fine. Took me a second to get it:

- `ethernaut` = the big registry contract that tracks my progress. `owner`, `submitLevelInstance`, all that lives here.
- `contract` = the little level instance I'm actually supposed to break.

## Second thing: the Promise thing

Every single call gave me `Promise { <pending> }` and I stared at it like it was broken. It wasn't. I just forgot these are async. Once I started typing `await` in front of everything, the actual values showed up. Alternatively you can click the little arrow and read the `<value>` inside the promise, which I did a few times before the penny dropped. Lesson: **`await` your calls.** Every time.

## The breadcrumb chase 🍞

The contract basically walks you through itself, each method pointing at the next:

- `info()` → go to `info1()`
- `info1()` → try `info2()` with `"hello"`
- `info2("hello")` → check `infoNum`
- `infoNum` → `42`
- `info42()` → look at `theMethodName`
- `theMethodName()` → "method7123949"
- `method7123949()` → "submit the password to `authenticate()`"

Two dumb mistakes I made in here, writing them down so I stop doing them:

- Typed `info2(hello)` → `hello is not defined`. Right, no quotes = JavaScript thinks it's a variable. Strings need `"quotes"`. 🙃
- Typed `info2()` with nothing → yelled at me about wrong number of parameters. The ABI already knows it wants one argument and refuses before it even sends. Kind of nice actually.

## Where I actually got stuck 🧱

The trail says "submit the password to `authenticate()`." Cool. What password?? I tried `authenticate(7123949)` because that number was in the method name and I figured, eh, worth a shot. Nope. That just sat there pending and did nothing useful — the number was part of the *method name*, not the password. Rookie move but honestly a reasonable guess.

Then it clicked, and honestly kind of by accident. I started typing `contract` in the console and the autocomplete dropdown popped up listing everything on it — and there it was, `password`, sitting right in the list. So I just called it:

```js
await contract.password()   // → "ethernaut0"
```

...and it handed me the password. No guessing, no cracking, literally just readable. 😑

Went and read the source afterwards (Ethernaut only shows it once you've finished the level) and that's when the *why* landed:

```solidity
string public password;
```

That word `public` is the whole trick. In Solidity, `public` on a variable means the compiler auto-generates a **free getter function** with the same name — which is exactly the `password()` the autocomplete showed me. I didn't need to understand that to solve it, but now I get why it worked.

Ways I could've spotted it even faster (noting for next time):
- `contract.abi` lists it as a `view` function too, if the dropdown hadn't tipped me off

## The solve ✅

```js
const p = await contract.password()        // "ethernaut0"
await contract.authenticate("ethernaut0")             // this one's a real tx, MetaMask popped up + cost gas
await contract.getCleared()                // true 🎉
```

Then Submit instance and got spammed with `ᕦ(ò_óˇ)ᕤ Well done` about twenty times, which was very validating.

(My tx, for the record: `0x1fc5a16ef...` — that password and tx are specific to my instance, everyone gets their own.)

## The thing I want to actually remember 🧠

It's not "public variables bad." It's: **nothing on a blockchain is secret.** Here it's handed to me on a plate via the getter, but even a `private` variable isn't safe — `private` only controls what *other Solidity code* is allowed to read. It does nothing to hide the actual bytes sitting in the contract's storage, which anyone can read straight off the chain with a storage-slot lookup. 

If something genuinely needs to stay secret, it can't sit on-chain as plain text. Hash it, commit-reveal it, keep it off-chain. On-chain = public. Burning that in. 🔥

---

**tl;dr for future me:** `ethernaut` ≠ `contract`. `await` everything. Strings need quotes. `public` = free getter. And the chain keeps no secrets.

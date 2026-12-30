# AutoMinhLinh

I run websites and maintain a few tools for the checks I want before shipping a change.

### [Web Growth Guard](https://github.com/autominhlinh/web-growth-guard)

The Vietnamese page reads perfectly. Its canonical link points to the English page. [Find the two broken tags](https://autominhlinh.github.io/web-growth-guard/check/) in a sample export.

### [AI Change Guard](https://github.com/autominhlinh/ai-change-guard)

An agent changed the checkout route. Someone fixed the tax rate in the same file afterwards. [Undo just the route in a preview](https://autominhlinh.github.io/ai-change-guard/). For your own files, save a checkpoint before the edit.

### [CartParity](https://github.com/autominhlinh/cartparity)

Shipping became free. The discount shrank by $5. The buyer still owes $95. [Check which fix worked](https://autominhlinh.github.io/cartparity/kit.html).

## A question I keep asking

Would I add a dependency for this? For one cart with a fixed format, I would keep a short assertion on shipping and discount. When a second system reports the same order differently, I want to know which parts I can still compare. [See the comparison](https://github.com/autominhlinh/cartparity/blob/main/BENCHMARK.md).

I also maintain [Telegram Link Toolkit](https://github.com/autominhlinh/telegram-link-toolkit) for offline links and QR codes.

I use AI to help write code and documentation. I’m responsible for what I ship. If a check gets something wrong, a small fictional example and the expected result are useful. Please keep customer data, private code and session files out of public issues.

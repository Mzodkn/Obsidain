Two or more actions happened at the same time,
## Types of Race Conditions
1. **Time-of-Check to Time-of-Use (TOCTOU)**: The site checks something  first  and uses it later.`checking if a product is available and at paying time someone buy it`
2. **Shared resource**: Multiple users try to change the same content `The last delete the previous `
3. **Atomicity violation**: atomic operation should happen all at once, , either fully done or not at all , when a part of process is running separately a request can sneak in between `Like ordering a product and while that the product price change`
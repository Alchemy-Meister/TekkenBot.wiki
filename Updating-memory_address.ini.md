# Memory Overwrite

## Health

`P1_HEALTH` and `P2_HEALTH` are pretty straightforward:
1. With Cheat Engine (CE) opened, go to any offline mode apart from practice mode and start a fight.
2. Once the fight has started, change the **scan type** to **2 Bytes** and then search for the value `170`, which is the max health in the offline mode.
3. How scroll down to the static addresses (green colored), preferably those starting with `14`.
4. With Player 2, hit the Player 1.
5. Check for any decreased value within the previously mentioned addresses.
6. Once found double click that row to add it to the address list down below.
7. Double click the Address column to open the **Change address** dialog.
8. Check the **Address textfield** and copy the number after the `+` symbol. This offset number will the `P1_HEALTH` value.
9. Now with Player 1, hit the Player 2 and repeat all the steps from 5 to 9 to obtain `P2_HEALTH` offset value.

You can validate the addresses by modifying their value through CE and check if the health of the players are also altered in Tekken.

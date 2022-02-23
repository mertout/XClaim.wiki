**Claim Expressions**

```
        Claim.getInstance().getClaimManager().hasClaim(p); //Checks the player's claim (return: true or false)
        Claim.getInstance().getClaimManager().hasClaimAtLoc(loc, p); //Matches player with chunk (return: true or false)
        Claim.getInstance().getClaimManager().PlayerToClaim(p); //Retrieves player's claim data information (return: data or null)
        Claim.getInstance().getClaimManager().getChunk(loc); //Retrieves data information in chunk (return: data or null)
        Claim.getInstance().getClaimManager().deleteClaims(data); //Deletes the claim of data
        Claim.getInstance().getClaimManager().deleteClaims(p); //Deletes the claim of player
```
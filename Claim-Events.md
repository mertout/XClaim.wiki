**Claim Events**

```java
    @EventHandler
    public void onClaimCreate(ClaimCreateEvent event) {
        if (!event.getPlayer().isOp()) {
            event.getPlayer().sendMessage("§cYou can't do that!");
            event.setCancelled(true);
        }
    }
    @EventHandler
    public void onClaimDelete(ClaimDeleteEvent event) {
        event.getPlayer().sendMessage("§cYou can't do that!");
        event.setCancelled(true);
    }
    @EventHandler
    public void onClaimExpire(ClaimExpireEvent event) {
        event.setCancelled(true);
    }
    @EventHandler
    public void onClaimBlockMove(ClaimBlockMoveEvent event) {
        event.setCancelled(true);
    }
    @EventHandler
    public void onClaimBlockMove(ClaimBlockMoveEvent event) {
        event.setCancelled(true);
    }
    @EventHandler
    public void onClaimDayRenew(ClaimDayRenewEvent event) {
        event.setCancelled(true);
    }
```
NeoCatLibUtils is a main class that provides this mod.

# Chat utils
## sendMessageToPlayer(String msg, Player plr):
  This function sends message to player.

## sendTranslatedMessageToPlayer(String key, Player plr):
  This function sends translated message to player.

# GUI utils
## RGBToDecimal(int r, int g, int b, int a)
  First three arguments used to create rgb colour. Latest one is alpha channel, that can be used to draw transparent text.

## RGBToDecimal(int r, int g, int b)
  The same function but without alpha channel.

## createGUIMessage(String msg)
  Creates a basic message on screen that appears and disappears (ClientSide)

## sendGUIMessage(String msg, ServerPlayer plr)
  Sends a basic message that appears and disappears (ServerSide)
  This function can be used from server to any player.

  Example: 
  ```
  @SubscribeEvent`
  public static void onChatted(ServerChatEvent event)`
  {
    NeoCatLibUtils.sendGUIMessage("Hey", event.getPlayer());
  }
  ```
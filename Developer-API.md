# Developer API
PictureAds' has a very (i mean very) simple developer API.

Just import the jar into your project (or use Jitpack).

Then, access the PictureAdsPlugin class. There will be two static methods.

```java
/**
   * Forcefully closes the displayed broadcast for the specified player.
   * This method will not do anything if the player doesn't have an active advertisement open.
   * <p>
   * This method is for developers to externally forcefully close broadcasts in PictureAds.
   *
   * @param player the player to force-close the advertisement
   */
  public static void forceEndBroadcast(Player player)

/**
   * Puts the provided image on a map in players' offhand.
   * Uses settings configured in the config.yml such as the delay, ignore_holding, etc.
   * <p>
   * This method is for developers to externally call broadcasts in PictureAds.
   *
   * @param image the image to display
   */
  public static void sendBroadcast(BufferedImage image)
```
_**-- Since 1.9.12 part of libGDX --**_

How to use the Sync class:

```java
public static void main(String[] args) {
	Lwjgl3ApplicationConfiguration config = new Lwjgl3ApplicationConfiguration();
	config.setTitle("abc");
	// [...]		

	new Lwjgl3Application(new WhateverApplication() {
		private Sync sync = new Sync();

		@Override
		public void render() {
			super.render();

			if (!Gdx.graphics.isFullscreen())
				sync.sync(Gdx.graphics.getDisplayMode().refreshRate);
		}
	}, config);
}
```
A Dialogue is an object that represents dialogue between the player and the plugin.

```java
dialogue = new Dialogue.Builder()
	.addPrompt(
		new Prompt.Builder()
			.setText("&eWhat is your age?")
			.setType(PromptInputType.INTEGER)
			// Code that runs when the plugin receives the input.
			.setOnReceiveInputAction( input -> {
				sender.sendMessage("You are " + input + " years old!");
			})
	)
	// Sequence to exit the dialogue.
	.setEscapeSequence("exit")
	// Code that runs when the dialogue ends.
	.setEndAction(cause -> {
		sender.sendMessage(ChatColor.BLUE + "This message is sent when the dialogue ends!");
	})
	.build();
```
We've made a simple dialogue that asks the player what their age is.
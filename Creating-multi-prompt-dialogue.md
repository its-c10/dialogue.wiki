Dialogues can have multiple prompts.

```java
Dialogue dialogue = new Dialogue.Builder()
	.addPrompt(
		new Prompt.Builder()
			.setType(PromptInputType.LETTERS)
			.setText("&eWhat is the nearest planet to the sun?")
			.setOnReceiveInputAction( (responder, input) -> {
				if(input.equalsIgnoreCase("Mercury")){
					responder.sendMessage(ChatColor.GREEN + "Your answer is correct!");
				}else{
					responder.sendMessage(ChatColor.RED + "Incorrect!");
				}
			})
			// This method allows you to introduce your own validation for input.
			.setOnValidateInputAction(input -> {
				String properInput = StringUtils.capitalize(input.toLowerCase());
				if(!VALID_PLANETS.contains(properInput)){
					sender.sendMessage(ChatColor.RED + "This is not a valid planet!");
					return false;
				}
				return true;
			})
	)
	.addPrompt(
		new Prompt.Builder()
			.setType(PromptInputType.INTEGER)
			.setText("&eHow many inches are in a foot?")
			.setOnReceiveInputAction( (responder, input) -> {
				int number = Integer.parseInt(input);
				if(number == 12){
					sender.sendMessage(ChatColor.GREEN + "Your answer is correct!");
				}else{
					sender.sendMessage(ChatColor.RED + "Incorrect!");
				}
			})
	)
	.setEndAction((player, cause) -> {
		sender.sendMessage(ChatColor.BLUE + "This message is sent when the dialogue ends!");
	})
	.setEscapeSequence("exit")
.build();
```

To see what some of these methods mean or do, take a look at the source code. Everything is heavily document!

# KDA Examples

### Using Builders
KDA provides a variety of 'builder' functions to create various JDA entities. The first one you may want to use is the `buildClient` (or `buildClientAsync`) function. This will block until JDA finishes building:
```kotlin
val jda: JDA = buildClient(AccountType.BOT) {
    setToken("hahagr8tokenm8")
    addEventListener(MessageListener())
}
```
The `buildClientAsync` function works in the same way, but uses the buildAsync method of the JDABuilder, which will build in the background, allowing you to do other computation while it is completing.

The other two standalone builder functions are `buildMessage` and `buildEmbed`, which work in similar ways, both using builder classes (`MessageBuilder` and `EmbedBuilder`) provided by JDA.
```kotlin
val messageToSend: Message = buildMessage {
    append("Hey guys, look at this embed!")
    setEmbed(buildEmbed {
        setTitle("Woah nice embed!")
        setDescription("So fancy!")
    })
}
```

### Using KPromise
KPromise is a versatile asynchronous future class, designed to create a promise from the result of a blocking or suspending function. KPromises may be created manually with the `promisify` function like so:
```kotlin
val promise: KPromise<String> = promisify {
    delay(1000) // Because KPromises use coroutines, suspending functions may be used
                // normally instead of using blocking functions, saving resources
    "Big long computation complete!"
}
```
KPromises have three methods to add callbacks, `then`, `catch`, and `accept`.

`then` accepts a function that receives the nullable result of the KPromise

`catch` accepts a function that receives the possible exception result of the KPromise

`accept` combines `then` and `catch`, adding both a success callback and a failure callback

KPromise callbacks are always executed in the order that they were added.
```kotlin
val randomPromise: KPromise<String> = promisify {
    delay(200)
    if (Math.random() > 0.5)
        throw Exception("Uh oh! Random things are random!")
    "Dodged a bullet!"
}
randomPromise then { result ->
    println("Woot! $result" ?: "Looks like result was null somehow") 
    // Will print "Dodged a bullet!" if the random number is less than 0.5
}
randomPromise catch { ex ->
    println("Whoops!")
}
randomPromise.accept({ result ->
    println("Cool! $result" ?: "Looks like result was null")
}, { ex -> 
    println("Oh noes!")
})
```
If the above KPromise completes exceptionally (its function throws an exception), the failure callbacks are executed in order, thus printing
```
Whoops!
Oh noes!
```
If the KPromise completes normally (the function returned a result), the success callbacks are executed in order, thus printing
```
Woot! Dodged a bullet!
Cool! Dodged a bullet!
```
`then`, `catch`, and `accept` all return KPromises, which makes chaining callbacks easier.
```kotlin
promisify {
    delay(7000)
    "Async for the win!"
} then { result ->
    println(result)
} catch { ex ->
    ex.printStackTrace()
}
```

The fourth option for using KPromises is `await`. The await function is a blocking function that returns the result of the KPromise if it completes normally, or throws the exception the KPromise resolved with.
```kotlin
val longPromise: KPromise<Long> = promisify {
    delay(10_000)
    return 123456789
}
println(longPromise.await()) // prints 123456789 after 10 seconds
```
You may also use KPromises in conjunction with RestActions.
The provided RestAction extensions are `promisify` (turns the RestAction into a KPromise), `then` (calls `promisify` and subsequently calls `then` on the resulting KPromise), `catch` (which works the same way as `then`), and `accept` (again, works the same way).

Calling `promisify`, `then`, `catch`, or `accept` on a RestAction automatically queues it.
```kotlin
val promise: KPromise<Message> = channel.sendMessage("Hey guys, KDA here!").promisify()
```
```kotlin
channel.sendMessage("Hey guys, JDA here!") then { 
    channel.sendMessage("And KDA!").promisify() 
}
```

### Using other extensions
KDA Provides a variety of other extension methods on JDA entities; at least one extension on each of the following:
* `Channel`
* `Guild`
* `JDA`
* `Member`
* `MessageChannel`
* `Message`
* `RestAction`
* `Role`
* `User`

A handful of examples of how to use KDA's extensions are listed below.

```kotlin
val sentMessagePromise: KPromise<Message> = event.channel sendTextAsync { 
    "Discord.jar is a meme"
}
```
```kotlin
val reply: Message = message.reply { 
    append("U WOT")            // Using a MessageBuilder inline
    setEmbed(buildEmbed {
        setDescription("U mad bro")
    })
}
```
```kotlin
val channelCopy: Channel = event.channel.createCopy()
```
```kotlin
val roleCopy: KPromise<Role> = event.member.roles[0].createCopyAsync() 
    // This assumes they have at least one role.
```
```kotlin
val newTextChannel: TextChannel = event.guild.buildTextChannel("new-channel") {
    setTopic("Discuss new features here!") // buildTextChannel and buildVoiceChannel 
    setNSFW(false)                         //    (and their async versions)
}                                          // all use ChannelAction as a builder class.
                                           // The non-async versions are blocking, 
                                           // the async versions return KPromises.
```
```kotlin
val voiceChannelPromise = event.guild.buildVoiceChannelAsync("Sik Toons") {
    setParent(voiceChannelsCategory)
    setUserLimit(5)
}
```

### Awaiting events
KDA provides a simple way to wait for any event from Discord through the `KEventWaiter` class combined with KPromises.

Waiting for a single message from the same author as the original message within 5 seconds is this simple:
```kotlin
event.channel.awaitMessages(count = 1, timeoutMS = 5000) { msgEvent -> 
    msgEvent.author.idLong == event.author.idLong } then { results ->
    if (results!!.size == 0) // !!. call is used because KPromises are null-safe, but KEventWaiter never returns null  
        event.channel sendTextAsync { "Y U no reply?!" }
    else  
        event.channel sendTextAsync { "I see you replied to my message. Good." }
} 
```
Or awaiting a different event directly from a JDA instance:
```kotlin
jda.awaitEvents(GenericGuildVoiceEvent::class.java, count = 5).accept( { results ->
    println("${results!!.size} voice events")
}, { ex ->
    ex.printStackTrace()
})
```

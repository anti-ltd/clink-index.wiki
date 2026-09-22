> **Synced from [clinkkeys.app/docs](https://clinkkeys.app/docs). Do not edit this wiki by hand — changes are overwritten on the next sync.**

# Creator

Make a panel or an action here, in the browser. It runs while you build it, it writes the script Clink will run, and it hands you the file your phone opens.

The interactive panel/action builder runs in the browser on the live docs. Open [clinkkeys.app/docs/creator](https://clinkkeys.app/docs/creator/).

> The builder needs JavaScript. Without it the script below is still a working starter, and the reference pages carry the rest.

> Nothing here leaves the browser. The file is written on this device, and no part of it is sent anywhere.

## Starter scripts

```
def initial():
    return {"count": 0}

def view(state):
    return vstack([
        text("Count: " + str(state["count"]), size=22, weight="bold"),
        hstack([
            button("-", set={"count": state["count"] - 1}),
            button("+", set={"count": state["count"] + 1}),
        ]),
        button("Insert", insert=str(state["count"]), style="primary"),
    ])
```

```
def transform(text):
    text = text.strip()
    text = text.upper()
    text = text + "!"
    return text
```

## Onto your phone

1. Download the .clinkpanel file. On an iPhone it lands in Files.
2. Open it. Clink stores it with a fresh id, so importing the same one twice never overwrites the first.
3. Switch it on in Clink, then open it from the keyboard.

1. Download the .clinkext file. On an iPhone it lands in Files.
2. Open it. Clink stores it with a fresh id, so importing the same one twice never overwrites the first.
3. Switch it on in Clink, then open it from the keyboard.

See also [[Panels]] and [[Actions]].

---

Canonical: [clinkkeys.app/docs/creator/](https://clinkkeys.app/docs/creator/)

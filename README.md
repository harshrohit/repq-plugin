# RepQ Coach

RepQ Coach brings your [RepQ](https://repq.nessaworks.com) strength training into Claude. RepQ is an iPhone app that plans your training one week at a time from what you actually lift. With this plugin, Claude can answer "what's my workout today?", explain how a lift is progressing and why its weight changed, log a workout you did without your phone, and change or plan your week.

RepQ gives training suggestions, not medical advice.

## What's inside

- **RepQ connector** (`.mcp.json`): RepQ's remote server at `https://mcp.repq.nessaworks.com/mcp`. You sign in with your RepQ account (Sign in with Apple). It reads the copy of your RepQ data that your iPhone syncs, and, only if you allow it when you connect, sends workouts and plan changes to RepQ's inbox.
- **RepQ Coach skill** (`skills/repq-coach/SKILL.md`): teaches Claude how to coach with that data: start from your goal, equipment, unit and current week; respect deload weeks and max-effort tests; take pain seriously without diagnosing; confirm before logging anything; change only what you ask; and, if you let your AI coach plan your weeks, offer to plan next week near the week's end.

The plugin contains no code that runs on your computer. It sends nothing anywhere except to the RepQ connector above.

## How changes reach your plan

Nothing Claude sends changes your training right away. Workouts and plans wait in RepQ's inbox until you next open RepQ on your iPhone. RepQ checks every plan against your equipment, injuries and safe weight jumps, fixes what it can with a note, and asks you to accept it, unless you chose to let your AI coach manage your plan.

## Install

In Claude, find RepQ Coach in the plugin directory and add it, then connect RepQ on the plugin's Connectors tab. In Claude Code:

```
/plugin install repq --marketplace harshrohit/repq-plugin
```

## Requirements

- RepQ on an iPhone, signed in, with AI coach turned on in Settings > AI coach.

## Support

- Help: https://github.com/harshrohit/repq-plugin/issues
- Privacy policy: https://repq.nessaworks.com/privacy/
- Terms: https://repq.nessaworks.com/terms/

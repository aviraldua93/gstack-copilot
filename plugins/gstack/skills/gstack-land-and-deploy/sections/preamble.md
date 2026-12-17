<!-- AUTO-GENERATED from hoist -->
<!-- Regenerate: bun run gen:skill-docs -->
# gstack shared preamble 06ed5172d7a4

## Claims Need Evidence
Probe;err/doc;cmd+rev,stderr,gaps,null=ok,1x

## Ground Rules
Ban:`env`,bare `printenv`,`set`/`-x`,`export`/`-p`/`-n`/`$(...)`,`declare -p`/`-x`,`typeset -p`,`git config --list`/`-l`,`ps aux`/`-ef`/`-o args`,`docker top ... args`,`docker inspect` Env;Use:git config --get,[ -n "${NAME:-}" ] && echo set,$GSTACK_BIN/gstack-paths --get GSTACK_STATE_ROOT,gstack-pr-wait <n> --until green

## Completion Status & Questions
DONE/DONE_WITH_CONCERNS/BLOCKED/NEEDS_CONTEXT;last,PLAN MODE EXCEPTION;--outcome success|error|abort|unknown;--used-browse yes|no;E/S:err;RIFC:Full
```bash
[ -d "${GSTACK_ROOT:-/-}/bin" ]&&[ -d "$GSTACK_ROOT/lib" ]||{ _r=$(git rev-parse --show-toplevel 2>/dev/null)/.copilot/skills/gstack;[ -d "$_r/bin" ]||_r=~/.copilot/skills/gstack;[ -d "$_r/bin" ]||{ echo "gstack: no install found (tried $_r). Fix: ./setup --host copilot from your gstack checkout; ./setup --status shows it.">&2;exit 1;};GSTACK_ROOT=$_r;}
GSTACK_BIN=$GSTACK_ROOT/bin
$GSTACK_BIN/gstack-skill-end --skill SKILL_NAME --outcome OUTCOME --session-id ID --tel-start TS --used-browse YN --error-message "E" --failed-step "S" --exit-reason R --invoked I --model-family F --checks C 2>/dev/null || true
```
- Ask one decision per `AskUserQuestion`: body:ELI10:,Recommendation: X because <why>,"Pros / cons:" (✅/❌),Net:,"options differ in kind" if kind-based;option label:(recommended);headless=BLOCKED;CONDUCTOR_SESSION: true=prose+STOP;QUESTION_TUNING: true=`gstack-question-preference`,`<gstack-qid:id>`;Recoverable:undo harm?,unknown!=reversible,keep controls;Full:$GSTACK_ROOT/references/preamble-full.md

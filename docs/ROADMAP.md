# Roadmap to 1.0

1.0 is a deployed app in which a procedural object can be built from nothing, saved, opened again and exported as a mesh. Each stage is a GitHub issue holding its task list; this file gives the order and what "done" means. Design stays in [ARCHITECTURE.md](ARCHITECTURE.md) and the ADRs.

Written 2026-12-08, from a review of the code at that date: the snippet language and its library were about three quarters of the code, against eight node types, no saved scenes and a viewport that only displays. So the library is frozen until stage 4 is done, and the stages below widen everything else.

| Stage | Issue | Holds | Done when |
|---|---|---|---|
| 0. Hygiene | [#23](https://github.com/mishazawa/123dini/issues/23) | lovely-nodes from npm, CI, worktree cleanup, the three open decisions | tests run in any worktree and in CI |
| 1. The scene survives | [#24](https://github.com/mishazawa/123dini/issues/24) | save and open a file, autosave, the stash in browser storage | a reload loses nothing |
| 2. Groups and selection | [#25](https://github.com/mishazawa/123dini/issues/25) | a Group parm on every node, Group, Blast, viewport picking, the spreadsheet of the selected node | faces can be picked, grouped and deleted |
| 3. Data model | [#26](https://github.com/mishazawa/123dini/issues/26) | open polylines, `N` and `Cd` in the viewport, ear clipping | Line and Curve draw as lines |
| 4. Modeling nodes | [#27](https://github.com/mishazawa/123dini/issues/27) | PolyExtrude, Normal, Fuse, Reverse, Divide, Subdivide, Mirror, Clip, Sweep, PolyBevel; Sphere, Tube, Circle, Torus, Line | a table or a small house is modelled without a wrangle |
| 5. Procedural glue | [#28](https://github.com/mishazawa/123dini/issues/28) | Null, Switch, attribute nodes, Scatter, Sort, Measure, Bound, For-Each | one asset gives variations from its parms |
| 6. Speed | [#29](https://github.com/mishazawa/123dini/issues/29) | cook off the main thread, incremental viewport buffers, spreadsheet | a million points without freezing the page |
| 7. Release | [#30](https://github.com/mishazawa/123dini/issues/30) | OBJ and glTF export, OBJ import, deploy, examples | a link can be handed to someone |

## Order

- Stage 0 first: everything else is built in worktrees, and they cannot run the tests while lovely-nodes is a relative path.
- Stages 1 and 2 can run side by side; they touch different code.
- Stage 3 comes before the stage 4 nodes that need open polylines (Line, Sweep, an edge extrude). The rest of stage 4 does not wait for it.
- Stage 6 moves earlier if cooks start to freeze the page during stage 4.

## Not in 1.0

- Boolean.
- Parm tuples (`t` as one vector parm): waits for lovely-nodes.
- New snippet library functions, unless a node of stage 4 or 5 needs one.

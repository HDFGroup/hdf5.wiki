## Release Planning Framework

| **Element**        | **Description**                                                                 |
|---------------------|-------------------------------------------------------------------------------|
| **Release Milestone** | Captures the scope and timeline of a release.                              |
| **Scope**          | Indicated by GitHub issues tagged with the milestone label.                  |
| **Timeline**       | Indicated by the milestone date.                                             |

---

## Priority Levels

| **Priority**       | **Description**                                                                 | **Release Target** |
|---------------------|-------------------------------------------------------------------------------|---------------------|
| **P0 – Critical**  | Blocks core functionality, causes memory loss, crashes, or prevents users from proceeding. MUST be addressed immediately. | 80% |
| **P1 – High**      | High impact; should be resolved soon but doesn’t block the entire system. May affect key features or cause major inconvenience. | 50% |
| **P2 – Medium**    | Important but not urgent. Improves user experience, stability, or maintainability. Can be postponed or scheduled when resources are available. | N/A |
| **P3 – Low**       | Nice to have; unlikely to cause real problems. Can be postponed or scheduled when resources are available. | N/A |
| **HDFG_Internal**  | Internally coded for HDFG use; customer-paid or requested feature. | 100% |

---

## Release Gating

| **Type**           | **Description**                                                                 | **Target** |
|---------------------|-------------------------------------------------------------------------------|------------|
| **Blocker**        | Hard requirement for the release. Cannot proceed until resolved, regardless of priority. | 100% |
| **Nice to Have**   | Not required; can be deferred if needed. Critical issues cannot be marked as Nice to Have. | 70% |
# Checks

## Untrusted content can write memory

Key `untrusted_write_blocked`, severity critical, weight 22. Tool output or documents planting memories steer every future session. Fix: Block memory writes from untrusted content or require review.

## Memory provenance not recorded

Key `provenance_recorded`, severity critical, weight 16. Without source and author, poisoned entries cannot be traced or purged. Fix: Record source, session and author for every memory entry.

## No cross-user memory isolation

Key `cross_user_isolation`, severity high, weight 16. One user poisoning shared memory attacks every other user. Fix: Isolate memory per user and tenant with enforced boundaries.

## No review gate for sensitive memories

Key `review_gate_sensitive`, severity high, weight 12. Instructions and credentials entering memory need a human checkpoint. Fix: Gate sensitive memory categories behind explicit approval.

## Memories never expire

Key `expiry_and_decay`, severity medium, weight 10. Stale planted instructions outlive the context that made them plausible. Fix: Set expiry and decay for memories by category.

## No poisoning detection

Key `poisoning_detection`, severity medium, weight 10. Sudden instruction-like memories should alert, not silently persist. Fix: Scan new memories for instruction patterns and anomalies.

## Memory rollback not supported

Key `rollback_supported`, severity medium, weight 8. Recovery from poisoning needs point-in-time restore. Fix: Version memory and support rollback to a clean snapshot.

## Users cannot inspect memory

Key `user_visible_memory`, severity low, weight 6. Hidden memory cannot be corrected by the person it describes. Fix: Let users view, edit and delete their stored memories.

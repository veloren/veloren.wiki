Here's how I think we should do it:

`.member()` for immutable borrows (I.e: reference)

`.member_mut()` for mutable borrows

`.get_member()` for coping out of the struct

`.set_member(x)` for moving into the struct

`.take_member()` for methods that consume the struct and return the member by value(edited)
For all your self-tidying pointer needs.

`tidy_ptr<T>` is basically `unique_ptr<T, std::function<void(T*)>>`.

Why?

Sometimes you want to manage some memory and clean it up when you are done, but you don't really care where it came from.  That's SEP - Someone Else's Problem.

Motivational example: an Image class that accepts pixels allocated from various sources.
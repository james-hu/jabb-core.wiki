# WaitStrategy

`Thread.sleep(long durationInMillis)` has been used by people for many years. The goal is just to pause the execution of the code, wait a while, then resume. There are in fact other means to achieve the same goal. That's why there is the `WaitStrategy` interface. It hides the actual implementation.

# BackoffStrategy

It is an interface about how to compute the backoff duration based on number of attempts already performed.
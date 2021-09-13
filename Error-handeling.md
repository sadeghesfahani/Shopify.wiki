# Decorator
to avoid mess as much as possible, the decorator method has been used for wrap all the necessary functions and method with appropriate try and expect block. due to our special design behind the abstract market, all the `DoesNotExist` errors for any model can be caught easily by pass the `targerObject` to the decorator to avoid repeating over and over again for every single possible model.

```
def handleError(target_object):
    def decorator_handleError(func):
        @functools.wraps(func)
        def wrapper_handleError(*args, **kwargs):
            try:
                return func(*args, **kwargs)
            except target_object.DoesNotExist:
                raise Http404
            except PermissionDenied as msg:
                raise PermissionDenied(msg)
            except AttributeError:
                pass
        return wrapper_handleError

    return decorator_handleError
```
this is the implementation of error handler for project. to use it anywhere, you should pass the model object to check `DoesNotExist` for it.

# Implementation
to avoid overriding frequently used methods of `BaseMarketManager`, inner funct‍ions has been used to provide us with `self` and `cls` object base on what class we are using. this is the implementation of `selectById` and ‍‍`fetch‍` methods:

```@classmethod
    def selectById(cls, identifier):
        @handleError(cls.targetObject)
        def wrapper():
            return cls.targetObject.objects.get(id=identifier)

        return wrapper()

    def fetch(self):
        @handleError(self.targetObject)
        def wrapper():
            objects = self.getClass().targetObject.objects.filter(**self.querySet).order_by(
                self.order_by) if self.order_by else self.getClass().targetObject.objects.filter(**self.querySet)
            return objects[self.limits[0]:self.limits[1]] if self.limits else objects

        return wrapper()
```
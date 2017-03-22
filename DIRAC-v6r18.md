##RSS

The below policy needs to be added in the CS under `Operations > Defaults > ResourceStatus > Policies`:
```
PropagationPolicy
{
  matchParams
  {
    element = Site
  }
  policyType = PropagationPolicy
}
```
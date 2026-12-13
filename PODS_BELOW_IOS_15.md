# Pods with a minimum below iOS 15

Some of its pods still declare iOS 11 or 12 while their dependencies require iOS 15, so on Xcode versions that accept those targets the build can fail with `compiling for iOS 12.0, but module '...' has a minimum deployment target of iOS 15.0`. Raise every pod to iOS 15 in your `Podfile`:

```ruby
post_install do |installer|
  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      if config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'].to_f < 15.0
        config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '15.0'
      end
    end
  end
end
```

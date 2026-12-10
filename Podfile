platform :ios, '15.0'

target 'TapApplePayKit-Example' do
  # Comment the next line if you don't want to use dynamic frameworks
  use_frameworks!
pod 'CommonDataModelsKit-iOS'
  # Pods for TapApplePayKit-Example

end

target 'TapApplePayKit-iOS' do
  # Comment the next line if you don't want to use dynamic frameworks
  use_frameworks!
 pod 'CommonDataModelsKit-iOS'
 pod 'TapNetworkKit-iOS'
 pod 'TapApplicationV2'
 pod 'TapCardVlidatorKit-iOS', '>= 1.0.25'
  # Pods for TapApplePayKit-iOS

end

# The pinned pods still declare iOS 11 to 13, which Xcode 27 no longer builds for.
post_install do |installer|
  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      if config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'].to_f < 15.0
        config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '15.0'
      end
    end
  end
end

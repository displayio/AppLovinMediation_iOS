platform :ios, '15.0'

target 'AppLovinMediation' do
  use_frameworks!
pod 'DIOSDK', '4.8.1'
pod 'AppLovinSDK', '13.6.4'
end

post_install do |installer|
  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '15.0'
    end
  end
end

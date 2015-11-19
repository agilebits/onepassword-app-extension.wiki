## Adding the 1Password extension to a custom UIActivityViewController

This new capability is offered since version `1.1.3` of `1Password App Extension API` and 1Password for iOS 5.3 and it is showcased in the attached [sample projects](https://com-agilebits-users.s3.amazonaws.com/rad/Custom%20UIActivityViewController.zip). 

#### This new feature is only available for the Web View Filling scenario (`org.appextension.fill-browser-action`)

It is the equivalent of 

```objective-c
- (IBAction)fillUsing1Password:(id)sender {
    [[OnePasswordExtension sharedExtension] fillItemIntoWebView:self.webView forViewController:self sender:sender showOnlyLogins:NO completion:^(BOOL success, NSError *error) {
        if (!success) {
            NSLog(@"Failed to fill into webview: <%@>", error);
        }
    }];
}
```

So here's how to set it up:

1. Make sure that your view controller implements the `UIActivityItemSource` protocol.

	```objective-c
	@interface WebViewController() <UISearchBarDelegate, WKNavigationDelegate, UIActivityItemSource>
	```
	
2. Implement the following methods of the `UIActivityItemSource` protocol in your view controller, as shown in the example below.

	```objective-c
	#pragma mark - UIActivityItemSource Protocol

	- (id)activityViewControllerPlaceholderItem:(UIActivityViewController *)activityViewController {
		// Return the current URL as a placeholder
		return self.webView.URL;
	}

	- (id)activityViewController:(UIActivityViewController *)activityViewController itemForActivityType:(NSString *)activityType {
		if ([[OnePasswordExtension sharedExtension] isOnePasswordExtensionActivityType:activityType]) {
			// Return the 1Password extension item
			return self.onePasswordExtensionItem;
		}
		else {
			// Return the current URL
			return self.webView.URL;
		}
	}

	- (NSString *)activityViewController:(UIActivityViewController *)activityViewController dataTypeIdentifierForActivityType:(NSString *)activityType {
		// Because of our UTI declaration, this UTI now satisfies both the 1Password Extension and the usual NSURL for Share extensions.
		return @"org.appextension.fill-browser-action";
	}
	```
	**Important:** Only `org.appextension.fill-browser-action` is conformed with the `public.url` UTI.

3. Add an action for the share sheet button (the code that will present the `UIActivityViewCotroller`) in a similar fashion to the example below.

	```objective-c
	- (IBAction)fillUsing1Password:(id)sender {
		OnePasswordExtension *onePasswordExtension = [OnePasswordExtension sharedExtension];

		// Create the 1Password extension item.
		[onePasswordExtension createExtensionItemForWebView:self.webView completion:^(NSExtensionItem *extensionItem, NSError *error) {

			if (extensionItem == nil) {
				NSLog(@"Failed to create an extension item: <%@>", error);
				return;
			}

			// Initialize the 1Password extension item property
			self.onePasswordExtensionItem = extensionItem;

			NSArray *activityItems = @[ self ]; // Add as many custom activity items as you please

			// Setting up the activity view controller
			UIActivityViewController *activityViewController = [[UIActivityViewController alloc] initWithActivityItems:activityItems  applicationActivities:nil];

			if ([sender isKindOfClass:[UIBarButtonItem class]]) {
				activityViewController.popoverPresentationController.barButtonItem = sender;
			}
			else if ([sender isKindOfClass:[UIView class]]) {
				activityViewController.popoverPresentationController.sourceView = [sender superview];
				activityViewController.popoverPresentationController.sourceRect = [sender frame];
			}

			activityViewController.completionWithItemsHandler = ^(NSString *activityType, BOOL completed, NSArray *returnedItems, NSError *activityError) {
				// Executed when the 1Password Extension is called
				if ([onePasswordExtension isOnePasswordExtensionActivityType:activityType]) {
					if (returnedItems.count > 0) {
						[onePasswordExtension fillReturnedItems:returnedItems intoWebView:self.webView completion:^(BOOL success, NSError *returnedItemsError) {
							if (!success) {
								NSLog(@"Failed to fill into webview: <%@>", returnedItemsError);
							}
						}];
					}
				}
				else {
					// Code for other custom activity types
				}
			};

			[self presentViewController:activityViewController animated:YES completion:nil];
		}];
	}
	```
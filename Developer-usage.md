## Adding crop functionality using the Form API

Per [Matthijs](https://www.drupal.org/node/2207135#comment-8615405), it is possible to also apply a crop button to images you add to custom forms using the Form API.

Below is an example of a basic custom usage:

```
    // Add an image field 
    $form['image'] = array(
      '#type' => 'managed_file',
      '#title' => t('Name of custom image'),
      '#description' => $upload_description,
      '#default_value' => $this->settings['image'],
      '#upload_location' => 'public://imagepath/',
      '#upload_validators' => $upload_validators,
    );

    //Add cropping tool
    if ($this->settings['image']) {
      // Manual Crop - requires build_id
      if (!isset($form['#build_id'])) {
        $form['#build_id'] = 'form-' . backdrop_random_key();
      }
      
      $file = file_load($this->settings['image']);
  
      // See manualcrop_default_widget_settings().
      $settings = array(
        'manualcrop_styles_mode' => 'include',
        'manualcrop_styles_list' => array(
          'thumbnail' => 'thumbnail',
        ),
        'manualcrop_require_cropping' => array(
          'thumbnail' => 'thumbnail',
        ),
      );
  
      // Add the crop tool and submit handler.
      manualcrop_croptool_process($form, $form_state, $form['image'], $file, $settings);
      $form['#submit'][] = 'manualcrop_croptool_submit';
    }
```    

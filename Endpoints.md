## Location Endpoint

### <ins>Endpoint</ins>

  `get /api/v1/location?location=`

  * Need: A valid city, street, or zip code in the uri

  * Example:

    * Request: `get /api/v1/location?location=80206`

    * Response:
      ```json
      {
        "data": {
          "id": null,
          "type": "location",
          "attributes": {
              "elevation": 5387,
              "humidity": 18,
              "location": "80206",
              "city": "Denver",
              "state": "CO"
          }
        }
      }
      ```

  * Error Response: Happens if location is not valid for API

    * Request: `get /api/v1/location?location=Colorado`

    * Example:
      ```json
      {
        "errors": {
          "status": "Not Valid",
          "message": "Location is not valid",
          "code": 404
        }
      }
      ```

## Recipe Endpoint

### <ins>Index Endpoint</ins>

  `get /api/v1/recipe?elevation=`

  * Need: A valid elevation in feet in the uri

  * Example elevation below 5000 feet:

    * Request: `get /api/v1/recipes?elevation=1000`

    * Response:
      ```json
      {
        "data": [
        {
          "id": "1",
          "type": "recipe",
          "attributes": {
            "title": "Chocolate Chip Banana Bread",
            "description": [
              "Preheat the oven to 350ºF. Prepare a 9x5 baking pan by lining it with parchment or foil and lightly spraying with nonstick spray.",
              "Mash the bananas with a fork or whisk. Whisk in the sugar, egg, vanilla, and vegetable oil.",
              "Mix in the flour, baking powder, baking soda, cinnamon, and salt. The batter will be lumpy.",
              "Fold in the chocolate chips.",
              "Pour the batter into the prepared baking pan (top with more chocolate chips if you want). Bake for 55-60 minutes (start checking for doneness with a toothpick at 55 minutes). Let cool."
            ],
            "category": "Bread",
            "cook_time": "1 HOUR 5 MINUTES",
            "ingredients": [
              {
                "Overripe Bananas": "3-4 medium"
              },
              {
                "Sugar": ".75 cups"
              },
              ...
            ],
            "images": [
              { "author": "image_by_pexels",
              "url": "https://lohi-api.s3.us-east-2.amazonaws.com/uploads/e92c335f-3ecf-46d4-8389-39b734876660?response-content-disposition=inline%3B%20filename%3D%22Image%20by%20Pexels%20from%20Pixabay%22%3B%20filename%2A%3DUTF-8%27%27Image%2520by%2520Pexels%2520from%2520Pixabay&response-content-type=image%2Fpng&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAWG7BWRKORFSLZC43%2F20211026%2Fus-east-2%2Fs3%2Faws4_request&X-Amz-Date=20211026T022420Z&X-Amz-Expires=604800&X-Amz-SignedHeaders=host&X-Amz-Signature=f2a362b867ada5316aac098762c470b2fd8d738375dc19c6d057222f2c683ef9" },
              {...}
            ]
            }
          },
          ...
        ]
      }
      ```

  * Example elevation above 5000 feet:

    * Request: `get /api/v1/recipes?elevation=6000`

    * Response:
      ```json
      {
        "data": [
        {
          "id": "1",
          "type": "recipe_high",
          "attributes": {
            "title": "Chocolate Chip Banana Bread",
            "description": [
              "Preheat the oven to 350ºF. Prepare a 9x5 baking pan by lining it with parchment or foil and lightly spraying with nonstick spray.",
              "Mash the bananas with a fork or whisk. Whisk in the sugar, egg, vanilla, and vegetable oil.",
              "Mix in the flour, baking powder, baking soda, cinnamon, and salt. The batter will be lumpy.",
              "Fold in the chocolate chips.",
              "Pour the batter into the prepared baking pan (top with more chocolate chips if you want). Bake for 55-60 minutes (start checking for doneness with a toothpick at 55 minutes). Let cool."
            ],
            "category": "Bread",
            "cook_time": "1 HOUR 5 MINUTES",
            "ingredients": [
              {
                "Overripe Bananas": "3-4 medium"
              },
              {
                "Sugar": ".75 cups - 0.75 tablespoons"
              },
              ...
            ],
            "images": [
              { "author": "image_by_pexels",
              "url": "https://lohi-api.s3.us-east-2.amazonaws.com/uploads/e92c335f-3ecf-46d4-8389-39b734876660?response-content-disposition=inline%3B%20filename%3D%22Image%20by%20Pexels%20from%20Pixabay%22%3B%20filename%2A%3DUTF-8%27%27Image%2520by%2520Pexels%2520from%2520Pixabay&response-content-type=image%2Fpng&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAWG7BWRKORFSLZC43%2F20211026%2Fus-east-2%2Fs3%2Faws4_request&X-Amz-Date=20211026T022420Z&X-Amz-Expires=604800&X-Amz-SignedHeaders=host&X-Amz-Signature=f2a362b867ada5316aac098762c470b2fd8d738375dc19c6d057222f2c683ef9" },
              {...}
            ]
            }
          },
          ...
        ]
      }
      ```
### <ins>Create Endpoint</ins>

  `post /api/v1/recipes`

  * Request: `get /api/v1/recipes`
      
      * Headers: { Content-Type = application/json }
      * Body:
        ```json
            {
             "title": "Brownies",
             "description": ["Step 1", "Step 2", "Step 3"],
             "category": "Cookies",
             "cook_time": "45 MINUTES"
             "ingredients": [
              {"title": "sugar", "quantity": "1", "unit": "cups"},
              {"title": "chocolate", "quantity": "1", "unit": "cups"},
              ...
             ]
            }

  * Response: 
     
     * Body: 
       ```json 
          {
           "data": {
              "id": "11",
              "type": "recipe",
              "attributes": {
                  "title": "Brownies",
                  "description": [
                      "Step 1",
                      "Step 2",
                      "Step 3"
                  ],
                 "category": "Cookies",
                 "cook_time": "45 MINUTES",
                 "ingredients": [
                 {"sugar": "1 cups"},
                 {"chocolate": "1 cups"}
                 ],
                 "images": []
             }
           }
         }

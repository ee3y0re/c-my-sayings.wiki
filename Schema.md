## Set Up
- `rails g model <SINGULAR NAME FOR TABLE>` to start creating the migration with timestamps creation line and model
- Add to the migration table like so:
```
class Create<PluralVersionOfTableName> < ActiveRecord::Migration[7.0] # Change for Rails 7
  def change
    create_table :<single_version_of_table_name> do |t|   # :categories is plural
      t.string :name, null: false     # Adjusted to common conventions
      t.text :description

      t.timestamps
    end

    add_index :categories, :name, unique: true  # Adding unique index
  end
end
```
- Run `rails db:migrate` and check schema to make sure updates match
- If there are errors, run a new migration with `rails db:migrate`
- Add data to the model file like the following examples:
```
# User.rb
class User < ApplicationRecord
  # === ASSOCIATIONS ===

  # A user writes many posts
  has_many :posts,
           foreign_key: :author_id,        # column in posts table
           class_name: "Post",             # actual model name
           inverse_of: :author,            # improves memory consistency
           dependent: :restrict_with_exception # prevent deleting author if posts exist

  # A user writes many comments
  has_many :comments,
           dependent: :destroy             # deleting user destroys comments

  # === VALIDATIONS ===

  validates :email,
            presence: true,
            uniqueness: true,
            length: { maximum: 255 },
            format: { with: URI::MailTo::EMAIL_REGEXP }

  validates :role,
            inclusion: { in: %w[admin editor writer] }

  # === CALLBACK EXAMPLE ===
  before_validation :normalize_email

  private

  def normalize_email
    self.email = email.downcase.strip if email.present?
  end
end

* Post.rb

class Post < ApplicationRecord
  # === ASSOCIATIONS ===

  # Custom association name
  belongs_to :author,
             class_name: "User",           # actual model
             foreign_key: :author_id,      # database column
             inverse_of: :posts,
             counter_cache: true,          # requires posts_count column on users
             touch: true                   # updates author's updated_at
             # optional: false is default in Rails 7+

  # Standard association
  belongs_to :category,
             optional: true                # allow uncategorized posts

  # One-to-many
  has_many :comments,
           dependent: :destroy,
           inverse_of: :post

  # Many-to-many through join model
  has_many :taggings,
           dependent: :delete_all          # skip callbacks for performance

  has_many :tags,
           through: :taggings

  # Polymorphic association
  has_many :images,
           as: :imageable,
           dependent: :destroy

  # Versioning
  has_many :revisions,
           dependent: :destroy

  # === VALIDATIONS ===

  validates :title,
            presence: true,
            length: { minimum: 3, maximum: 150 }

  validates :slug,
            presence: true,
            uniqueness: true

  validates :status,
            inclusion: { in: %w[draft scheduled published archived] }

  validates :views_count,
            numericality: { only_integer: true, greater_than_or_equal_to: 0 }

  validates :published_at,
            presence: true,
            if: -> { status == "published" }

  # === SCOPES (Common in CMS) ===

  scope :published, -> { where(status: "published") }
  scope :recent, -> { order(published_at: :desc) }

  # === CUSTOM VALIDATION ===

  validate :published_date_cannot_be_in_past_if_scheduled

  def published_date_cannot_be_in_past_if_scheduled
    if status == "scheduled" && published_at.present? && published_at < Time.current
      errors.add(:published_at, "cannot be in the past for scheduled posts")
    end
  end
end
```
- Make sure if there is table with association, the other half of the association bridge is made with the other table
- Test model by running `rails c`, create an instance of the model, then save the instance by chaining `.save!`
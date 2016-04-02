**pry**

```ruby
binding.pry
```

**rdtp**

```ruby
redirect_to ${1}_path
```

**rd**

```ruby
render :${1}
```

**cls**

```ruby
class ${1}
end
```

**mdl**

```ruby
module ${1}
end
```

**inc**
```ruby
include ${1}
```

**ext**

```ruby
extend ${1}
```

**ise**

```ruby
it { is_expected.to ${1} }
```

**hso**

```ruby
has_one :${1}
```

**hsm**

```ruby
has_many :${1}
```

**hsbm**

```ruby
has_and_belongs_to_many :${1}
```

**blt**

```ruby
belongs_to :${1}
```

**ech**

```ruby
${1}s.each do |${1}|
end
```

**def**

```ruby
def ${1}
end
```

**defp**

```ruby
def ${1}(${2})
end
```

**ps**

```ruby
puts ${1}
```

**pid**

```ruby
params[:id]
```

**strpr**

```ruby
params.require(${1}).permit(${2})
```

**prv**

```ruby
private
```

**fsl**

```ruby
# frozen_string_literal: true
```

**init**

```ruby
def initialize
end
```

**initp**

```ruby
def initialize(${1})
end
```

**letc**

```ruby
let(:${1}) { create(:${2}) }
```

**letb**

```ruby
let(:${1}) { build(:${2}) }
```

**letc!**

```ruby
let!(:${1}) { create(:${2}) }
```

**letb**

```ruby
let!(:${1}) { build(:${2}) }
```

**atf**

```ruby
let(:${1}) { attributes_for(:${2}) }
```

**atf!**

```ruby
let!(:${1}) { attributes_for(:${2}) }
```

**bf**

```ruby
before { ${1} }
```

**dsc**

```ruby
describe '${1}' do
end
```

**cnx**

```ruby
context '${1}' do
end
```

**sbj**

```ruby
subject { ${1} }
```

**anio**

```ruby
allow_any_instance_of(${1}).to receive(:${2}).and_return(${3})
```

**alw**

```ruby
allow(${1}).to receive(${2}).and_return(${3})
```

**ibl**

```ruby
it_behaves_like '${1}'
```

**dse**

```ruby
RSpec.shared_examples '${1}' do
  ${2}
end
```

**rrh**

```ruby
require 'rails_helper'
```

**fgd**

```ruby
FactoryGirl.define do
  factory :${1} do
    ${2}
  end
end
```

**fct**

```ruby
factory :${1} do
  ${2}
end
```

**fctp**

```ruby
factory_girl :${1}, parent: ${2} do
  ${3}
end
```

**ft**

```ruby
${1:key}: '${2}',
```

**gm**

```ruby
gem '${1}'
```

**exasc**

```ruby
extend ActiveSupport::Concern
```

**if**

```ruby
if ${1}
end
```

**ifel**

```ruby
if ${1}
else
end
```

**cid**
params[:${1}_id]
